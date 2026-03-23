# Fixing VS Code Webview Service Worker Registration Failure

**Bug:** [microsoft/vscode#122951](https://github.com/microsoft/vscode/issues/122951) (open since 2021, 131+ upvotes across duplicates, no fix merged)

**Error:** `InvalidStateError: Failed to register a ServiceWorker: The document is in an invalid state.`

## What's broken

When the service worker cache directory (`~/.config/Code/Service Worker/`) becomes corrupted — typically during VS Code updates or when multiple VS Code instances run — the Chromium `ServiceWorkerContainerClient` (a Mojo IPC pipe from the renderer to the browser process) is `null` at registration time. Chromium rejects with `InvalidStateError`, VS Code has **no retry logic for this case**, and the webview is permanently dead until the user manually deletes the cache directory.

The relevant code is in `src/vs/workbench/contrib/webview/browser/pre/index.html`, the `workerReady` promise (around line 248).

## The current code (simplified)

```javascript
const workerReady = new Promise((resolve, reject) => {
    if (disableServiceWorker) {
        return resolve();
    }

    if (!areServiceWorkersEnabled()) {
        return reject(new Error('Service Workers are not enabled...'));
    }

    const swPath = encodeURI(`service-worker.js?v=${expectedWorkerVersion}&...`);
    navigator.serviceWorker.register(swPath, { type: 'module' })
        .then(async registration => {
            // Version check — if wrong version, unregister and re-register ONCE
            const versionHandler = async (event) => {
                if (event.data.channel !== 'version') return;
                navigator.serviceWorker.removeEventListener('message', versionHandler);
                if (event.data.version === expectedWorkerVersion) {
                    return resolve();
                } else {
                    // Unregister old, register new, resolve regardless
                    return registration.unregister()
                        .then(() => navigator.serviceWorker.register(swPath))
                        .finally(() => { resolve(); });
                }
            };
            navigator.serviceWorker.addEventListener('message', versionHandler);

            // Post version message to controller...
            // (waits for controllerchange if no controller yet)
        }).catch(error => {
            // ← THIS IS WHERE THE BUG IS
            // No retry. No cache cleanup. Just reject forever.
            if (!onElectron && error instanceof Error
                && error.message.includes('user denied permission')) {
                return reject(new Error(`...enable third party cookies: ${error}`));
            }
            return reject(new Error(`Could not register service worker: ${error}.`));
        });
});
```

There are two problems:

1. **No retry on `InvalidStateError`**: The `.catch()` handler rejects the promise immediately. There is no attempt to unregister stale workers, clear caches, or retry.

2. **No recovery path**: Once `workerReady` rejects, the `content` message handler posts `fatal-error` back to the host and returns. The webview is dead. There is no mechanism to retry from the host side either.

Compare this to the **version mismatch** case, which already has retry logic: unregister → re-register → resolve via `.finally()`. The `InvalidStateError` case needs the same treatment.

## The fix

### Approach A: Retry with cache cleanup in `index.html` (recommended)

This is the smallest, most self-contained fix. It modifies only `index.html`.

**File:** `src/vs/workbench/contrib/webview/browser/pre/index.html`

Replace the `.catch()` block in the `workerReady` promise with:

```javascript
.catch(async error => {
    // Check if this is an InvalidStateError (corrupted SW cache)
    const isInvalidState = error instanceof DOMException
        && error.name === 'InvalidStateError';

    if (isInvalidState) {
        console.warn('Service worker registration failed with InvalidStateError. '
            + 'Attempting recovery by unregistering stale workers...');

        try {
            // Unregister all service workers for this scope
            const registrations = await navigator.serviceWorker.getRegistrations();
            await Promise.all(registrations.map(r => r.unregister()));

            // Clear the Cache Storage to remove any stale cached responses
            if ('caches' in self) {
                const cacheNames = await caches.keys();
                await Promise.all(cacheNames.map(name => caches.delete(name)));
            }

            // Retry registration once after cleanup
            const retryRegistration = await navigator.serviceWorker.register(
                swPath, { type: 'module' }
            );

            // Wait for the new service worker to activate
            const newWorker = retryRegistration.installing
                || retryRegistration.waiting
                || retryRegistration.active;

            if (newWorker) {
                if (newWorker.state === 'activated') {
                    return resolve();
                }
                newWorker.addEventListener('statechange', () => {
                    if (newWorker.state === 'activated') {
                        return resolve();
                    }
                });
            } else {
                return resolve(); // registration succeeded, trust it
            }
        } catch (retryError) {
            // Retry also failed — give up with a helpful error message
            return reject(new Error(
                'Could not register service worker after recovery attempt. '
                + 'Try deleting the "Service Worker" directory in your VS Code '
                + 'user data folder and restarting. '
                + `Original error: ${error}. Retry error: ${retryError}.`
            ));
        }
    }

    // Non-InvalidStateError failures (unchanged from current code)
    if (!onElectron && error instanceof Error
        && error.message.includes('user denied permission')) {
        return reject(new Error(
            `Could not register service worker. `
            + `Please make sure third party cookies are enabled: ${error}`
        ));
    }
    return reject(new Error(`Could not register service worker: ${error}.`));
});
```

**What this does:**

1. Detects `InvalidStateError` specifically (vs generic failures)
2. Unregisters all service workers for the current scope (cleans up corrupted state)
3. Clears the Cache Storage API (removes stale cached responses)
4. Retries registration once
5. Waits for the new worker to activate before resolving
6. If retry fails too, provides a helpful error message telling the user exactly what to delete

**What this does NOT do:**

- Does not touch any other files
- Does not add new dependencies
- Does not change the happy path (version match → resolve)
- Does not retry infinitely (one retry only)

### Approach B: Proactive cache cleanup on startup in `webviewElement.ts`

This approach prevents the corruption from causing errors in the first place.

**File:** `src/vs/workbench/contrib/webview/browser/webviewElement.ts`

Add a static method that runs once when the first webview is created:

```typescript
private static _hasValidatedServiceWorker = false;

private static async _validateServiceWorkerCache(
    environmentService: IWorkbenchEnvironmentService,
    logService: ILogService
): Promise<void> {
    if (WebviewElement._hasValidatedServiceWorker) {
        return;
    }
    WebviewElement._hasValidatedServiceWorker = true;

    // On Electron, check if the Service Worker cache directory exists
    // and clear stale registrations if the VS Code version has changed
    try {
        // Store current version and compare on next startup
        const versionKey = 'vscode-sw-version';
        const storedVersion = localStorage.getItem(versionKey);
        const currentVersion = environmentService.appVersion;

        if (storedVersion && storedVersion !== currentVersion) {
            logService.info(
                'VS Code version changed, clearing service worker cache'
            );
            // Signal to webviews that they should do a clean registration
            // (handled by passing a query param to index.html)
        }

        localStorage.setItem(versionKey, currentVersion);
    } catch {
        // localStorage may not be available
    }
}
```

This is a more defensive approach but requires touching two files and is harder to test.

### Approach C: Add a fallback content loading path (ambitious)

Instead of requiring the service worker, fall back to `postMessage`-based resource loading when SW registration fails. This would make webviews resilient to any SW failure.

**This is the "correct" fix** but it's a significant architectural change:

1. In `index.html`, when `workerReady` rejects, set a flag `useDirectLoading = true`
2. In the content iframe's fetch interceptor, check this flag and route resource requests through `postMessage` directly to the host instead of through the service worker
3. In `webviewElement.ts`, add a handler for direct resource requests

This would be ~100-200 lines of new code across 2-3 files. Not worth it for a first PR, but worth proposing in the issue discussion.

## Recommended strategy

**Submit Approach A** — it's the smallest possible fix, entirely contained in one file, and directly addresses the failure mode that 131+ users have reported. Here's the step-by-step:

### 1. Set up the VS Code dev environment

```bash
git clone https://github.com/microsoft/vscode.git
cd vscode
git checkout -b fix/sw-invalidstate-retry
yarn
```

### 2. Make the change

Edit `src/vs/workbench/contrib/webview/browser/pre/index.html`:
- Replace the `.catch()` block in the `workerReady` promise with the retry logic from Approach A above.

### 3. Update the CSP hash

The `index.html` file has an inline `<script>` tag. The Content-Security-Policy meta tag includes a `sha256` hash of this script. After modifying the script, you need to update the hash:

```bash
# Extract the script content and compute its SHA-256
node -e "
const fs = require('fs');
const crypto = require('crypto');
const html = fs.readFileSync('src/vs/workbench/contrib/webview/browser/pre/index.html', 'utf8');
const scriptMatch = html.match(/<script[^>]*>([\s\S]*?)<\/script>/);
const hash = crypto.createHash('sha256').update(scriptMatch[1]).digest('base64');
console.log('sha256-' + hash);
"
```

Update the `content` attribute of the CSP `<meta>` tag with the new hash.

### 4. Test the fix

Testing this bug is tricky because you need to reproduce the corrupted state:

```bash
# 1. Build VS Code
yarn watch

# 2. Run it
./scripts/code.sh

# 3. Open a markdown file (uses webview)
# 4. Close VS Code

# 5. Corrupt the SW cache to simulate the bug
# Truncate the SW database files
find ~/.config/Code\ -\ OSS/Service\ Worker/ -name "*.ldb" -exec truncate -s 0 {} \;
# Or just scramble the SW script cache
find ~/.config/Code\ -\ OSS/Service\ Worker/CacheStorage/ -type f -exec sh -c 'echo "corrupted" > "$1"' _ {} \;

# 6. Relaunch VS Code and open a markdown file
./scripts/code.sh

# Without the fix: "Error loading webview" appears
# With the fix: webview loads after a brief retry delay
```

You can also add a manual corruption test:

```javascript
// Temporary test: force the error path
navigator.serviceWorker.register(swPath, { type: 'module' })
    .then(async registration => {
        throw new DOMException('Simulated corruption', 'InvalidStateError');
        // ... rest of handler
    })
```

### 5. Lint and format

```bash
yarn eslint src/vs/workbench/contrib/webview/browser/pre/index.html
```

### 6. Submit the PR

Target the `main` branch. Reference these issues:
- Fixes #122951
- Fixes #125993
- Fixes #247035
- Fixes #253735

**PR title:** `Fix webview service worker InvalidStateError by retrying after cleanup`

**PR body:**

```markdown
## Problem

When the service worker cache becomes corrupted (typically during VS Code
updates or when multiple instances run simultaneously), `navigator.serviceWorker
.register()` fails with `InvalidStateError`. The current code has no retry
logic for this case, causing all webview-based features (markdown preview,
notebooks, extension UIs) to be permanently broken until the user manually
deletes `~/.config/Code/Service Worker/`.

This has been reported across 4+ issues over 5 years with 131+ upvotes.

## Fix

Detect `InvalidStateError` in the `.catch()` handler, unregister all stale
service workers, clear the Cache Storage, and retry registration once. If the
retry also fails, show a helpful error message telling the user exactly what
to delete.

## Test

1. Build and run VS Code
2. Open a markdown file (triggers webview)
3. Close VS Code
4. Corrupt the SW cache: `truncate -s 0 ~/.config/Code-OSS/Service\ Worker/**/*.ldb`
5. Relaunch and reopen the markdown file
6. Without fix: "Error loading webview" — permanently broken
7. With fix: webview loads after brief retry
```

## Files changed

| File | Change |
| ---- | ------ |
| `src/vs/workbench/contrib/webview/browser/pre/index.html` | Add retry logic with cache cleanup in the `workerReady` promise `.catch()` handler |

One file. ~30 lines added. Zero files deleted.

## Risks

- **Cache clearing is aggressive**: `caches.delete()` removes all Cache Storage entries for the origin, not just the service worker's entries. However, VS Code's service worker does not use the Cache API for caching (it's a pure fetch proxy), so there is nothing to lose.
- **Retry adds latency on failure**: The unregister → clear → re-register cycle adds ~100-500ms, but only on the error path. The happy path is completely unchanged.
- **`getRegistrations()` may return empty**: If the corruption is severe enough that no registrations exist, the cleanup is a no-op and the retry may also fail. In that case, the improved error message guides the user to the manual fix.

## What this does NOT fix

- The **root cause** in Chromium (the `ServiceWorkerContainerClient` being null for custom protocols after cache corruption). That would need to be fixed upstream in Electron/Chromium.
- The **architectural brittleness** of requiring a service worker with no fallback for all webview resource loading. A proper fix would add a `postMessage`-based fallback path, but that's a much larger change.
