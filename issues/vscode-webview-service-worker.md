# VS Code Webview Service Worker Registration Failure

**Error:** `Error loading webview: Error: Could not register service worker: InvalidStateError: Failed to register a ServiceWorker: The document is in an invalid state.`

**Affected version:** VS Code 1.110.1 (x64, Linux)

**Status:** Known, unfixed upstream bug. Tracked across multiple issues, all closed as duplicates pointing to [#122951](https://github.com/microsoft/vscode/issues/122951) which remains open with no fix merged.

## Existing GitHub Issues

| Issue | Date | Status |
|-------|------|--------|
| [#125993](https://github.com/microsoft/vscode/issues/125993) | 2021 | Closed (dup of #122951), 131 upvotes, 135+ comments |
| [#231271](https://github.com/microsoft/vscode/issues/231271) | 2024 | Closed (dup) |
| [#247035](https://github.com/microsoft/vscode/issues/247035) | Apr 2025 | Closed (dup) |
| [#253735](https://github.com/microsoft/vscode/issues/253735) | Jul 2025 | Closed (dup) |
| [#122951](https://github.com/microsoft/vscode/issues/122951) | 2021 | **Open** — root tracking issue, unresolved |

All issues are assigned to Matt Bierner (mjbvz), VS Code's webview maintainer. No PR or commit has been merged to fix the underlying problem.

---

## Full Error Stack Trace (from DevTools)

```
webviewElement.ts:411   Unrecognized feature: 'local-network-access'.
webviewElement.ts:491   An iframe which has both allow-scripts and allow-same-origin
                        for its sandbox attribute can escape its sandboxing.
index.html:994          Webview fatal error: Error: Could not register service worker:
                        InvalidStateError: Failed to register a ServiceWorker:
                        The document is in an invalid state..
notificationsAlerts.ts:42  Error loading webview: Error: Could not register service worker: ...
```

---

## Architecture: How VS Code Webviews Work

VS Code renders extension UI (markdown preview, Jupyter notebooks, Git Graph, etc.) inside **sandboxed iframes**. A service worker acts as a network proxy, intercepting fetch requests for workspace resources and routing them back to VS Code's main process via `postMessage`.

### The full flow

```
VS Code Host (webviewElement.ts)
  │
  ├── Creates <iframe> with:
  │     sandbox="allow-scripts allow-same-origin allow-forms
  │              allow-pointer-lock allow-downloads"
  │     allow="cross-origin-isolated; autoplay; local-network-access"
  │
  ├── Sets src to unique-origin/index.html?swVersion=N&...
  │     (each webview gets its own vscode-webview:// origin)
  │
  ▼
iframe (index.html)
  │
  ├── areServiceWorkersEnabled()?
  │     └── tries: !!navigator.serviceWorker (catch → false)
  │
  ├── navigator.serviceWorker.register('service-worker.js?v=N', {type:'module'})
  │     ├── Success → check version match → resolve workerReady
  │     ├── Version mismatch → unregister old + re-register
  │     ├── Failure (cookies blocked) → "enable third party cookies" message
  │     └── Failure (other) → "Could not register service worker: <error>"
  │                            ▲▲▲ THIS IS THE ERROR WE HIT ▲▲▲
  │
  ├── On 'content' message from host: await workerReady
  │     ├── Rejected → postMessage('fatal-error') back to host
  │     └── Resolved → render content
  │
  ▼
service-worker.js
  ├── skipWaiting() + clients.claim() for immediate activation
  ├── Intercepts fetch: proxies vscode-resource/localhost requests to host
  └── No caching — pure network proxy
  │
  ▼
VS Code Host
  └── Receives 'fatal-error' → notificationService.error("Error loading webview: ...")
```

The service worker is **architecturally essential** — without it, VS Code has no way to serve local workspace files to the webview iframe. There is no fallback path; if registration fails, the webview is dead.

---

## Root Cause Analysis

### What "InvalidStateError: The document is in an invalid state" actually means

This is **NOT a sandbox policy error**. Chromium has a separate, distinct `SecurityError` for sandbox violations. The `InvalidStateError` comes from a deeper layer.

In Chromium's source (`third_party/blink/renderer/modules/service_worker/service_worker_container.cc`), the `registerServiceWorker` method checks:

```cpp
// Check 1: Is the provider_ (Mojo connection to browser-process SW host) alive?
if (!provider_) {
    resolver->Reject(DOMException::Create(
        DOMExceptionCode::kInvalidStateError,
        "Failed to register a ServiceWorker: The document is in an invalid state."));
    return promise;
}

// Check 2: Is the V8 execution context still valid?
if (!script_state->ContextIsValid()) {
    exception_state.ThrowDOMException(
        DOMExceptionCode::kInvalidStateError,
        "The document is in an invalid state.");
    return {};
}
```

There are **two distinct failure modes** that produce the same error message:

### Failure Mode A: `provider_` is null (most common)

The `provider_` is a `ServiceWorkerContainerClient` — a Mojo IPC connection from the renderer to the browser process's service worker host. It is created when the document is initialized and associated with a valid storage partition.

It can be **null** when:
- The service worker cache directory (`~/.config/Code/Service Worker/`) is corrupted, typically during VS Code updates or when multiple VS Code instances run simultaneously
- The Electron/Chromium process restarted but the old service worker state was not cleanly torn down
- The custom protocol (`vscode-webview://`) was not properly registered with `ServiceWorkerSchemes` before the scheme registry was locked

This is the variant most VS Code users hit. It's a **race condition / cache corruption** issue.

### Failure Mode B: V8 context invalidated

The execution context has been destroyed — during navigation, page destruction, or for documents created via `document.write()`. Less common in VS Code's case but documented in [Chromium issue #40703966](https://issues.chromium.org/issues/40703966).

### The three console warnings explained

1. **`Unrecognized feature: 'local-network-access'`** — VS Code sets `allow="local-network-access"` on the iframe's feature policy. This is a [proposed Chromium feature](https://wicg.github.io/local-network-access/) that is not yet shipped in the Electron version VS Code bundles. **This is a warning, not the cause of the failure.** It means the iframe cannot make requests to `localhost`/`127.0.0.1` via this policy, but VS Code routes those through the service worker anyway.

2. **`An iframe which has both allow-scripts and allow-same-origin can escape its sandboxing`** — This is an informational console warning from Chromium. It warns that a malicious script inside the iframe could remove the sandbox entirely by navigating the iframe. VS Code accepts this risk because `allow-same-origin` is **required** for service worker registration (otherwise the origin is opaque and SWs are impossible). **This is also not the cause.**

3. **`Could not register service worker: InvalidStateError`** — This is the actual failure. The document's `ServiceWorkerContainerClient` (Mojo pipe to browser process) is null, so registration is rejected immediately.

---

## Why This Keeps Happening

The fundamental architectural issue:

1. VS Code **requires** service workers for webviews to function at all (no fallback)
2. Service workers are registered on a custom protocol (`vscode-webview://`) which historically had bugs in Electron's scheme registration (fixed in [electron#28326](https://github.com/electron/electron/pull/28326), March 2021)
3. Even after the Electron fix, the `ServiceWorkerContainerClient` can become null due to corrupted cache state — and VS Code has **no retry logic** for this case (only for version mismatches)
4. The service worker cache directory persists across VS Code restarts and updates, so corruption is sticky until manually cleared

### The spec tension

Per [w3c/ServiceWorker#1437](https://github.com/w3c/ServiceWorker/issues/1437): service workers were designed for persistent caching tied to a stable origin. VS Code uses them as ephemeral fetch interceptors on synthetic per-webview origins. This is an architectural mismatch — VS Code needs document-scoped fetch interception, but no web platform API provides this without service workers.

---

## Workarounds

### 1. Delete the corrupted service worker cache (most reliable)

```bash
# Linux
rm -rf ~/.config/Code/Service\ Worker/

# macOS
rm -rf ~/Library/Application\ Support/Code/Service\ Worker/

# Windows
rd /s /q "%APPDATA%\Code\Service Worker"
```

Then restart VS Code. This forces a clean service worker registration on next launch.

### 2. Kill all VS Code processes and restart

```bash
pkill -f code
code .
```

Sometimes the corruption is in-memory only and a full process kill resolves it.

### 3. Reboot

Multiple users report a system reboot resolves it — likely because it clears locked/corrupted IPC state that persists across VS Code restarts.

### 4. Reload the window

`Ctrl+Shift+P` → "Developer: Reload Window" — works if the issue is a transient race condition rather than persistent cache corruption.

---

## What a Proper Fix Would Look Like

VS Code could mitigate this in several ways (none have been implemented):

1. **Add retry logic for `InvalidStateError`**: Currently VS Code only retries on version mismatch. It could catch `InvalidStateError`, clear the service worker cache programmatically, and retry registration.

2. **Add a fallback content loading path**: Instead of requiring the service worker for all resource loading, VS Code could fall back to `postMessage`-based resource loading when SW registration fails (slower but functional).

3. **Clear stale SW state on startup**: VS Code could validate the service worker cache directory on startup and clear it if the stored version doesn't match the current VS Code version.

4. **Upstream Electron fix**: Electron could ensure that `ServiceWorkerContainerClient` is always created for documents on custom protocols registered with `allowServiceWorkers: true`, even when the cache is in a bad state.

---

## References

- [microsoft/vscode#122951](https://github.com/microsoft/vscode/issues/122951) — Root tracking issue (open)
- [microsoft/vscode#125993](https://github.com/microsoft/vscode/issues/125993) — 131 upvotes, most-discussed instance
- [microsoft/vscode#247035](https://github.com/microsoft/vscode/issues/247035) — Recent report (Apr 2025)
- [microsoft/vscode#253735](https://github.com/microsoft/vscode/issues/253735) — Recent report (Jul 2025)
- [electron/electron#28326](https://github.com/electron/electron/pull/28326) — Fix for custom protocol SW registration (2021)
- [electron/electron#20248](https://github.com/electron/electron/issues/20248) — Original Electron SW bug
- [w3c/ServiceWorker#1437](https://github.com/w3c/ServiceWorker/issues/1437) — Spec discussion on SW for unique origins
- [w3c/ServiceWorker#1390](https://github.com/w3c/ServiceWorker/issues/1390) — Spec discussion on iframe sandbox + SW
- [whatwg/html#10585](https://github.com/whatwg/html/issues/10585) — Proposal for `inherit-controller` sandbox value
- [Chromium issue #40703966](https://issues.chromium.org/issues/40703966) — SW registration from `document.write()` iframes
- [Chromium issue #41173455](https://issues.chromium.org/issues/41173455) — SW bypassing iframe sandbox (led to tightened enforcement)
- [Chromium Service Worker Security FAQ](https://www.chromium.org/Home/chromium-security/security-faq/service-worker-security-faq/)
