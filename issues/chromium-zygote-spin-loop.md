# Chromium Zygote Spin Loop on Non-Retriable Socket Errors

## Summary

A missing error classification in `Zygote::HandleRequestFromBrowser()`
(`content/zygote/zygote_linux.cc`) causes the zygote process to enter an
infinite tight loop when the browser-side socket becomes invalid. Instead
of exiting on fatal socket errors (e.g. `ENOTSOCK`, `EBADF`), the function
logs the error and returns `false`, which the caller interprets as "no
request to process, keep polling." Because `ppoll` immediately returns
`POLLIN` on a bad file descriptor, the loop never blocks, spinning at
100% CPU and flooding syslog at a rate of thousands of messages per
second. On affected systems this can generate hundreds of gigabytes of
log data.

**Observed impact:** 313 GB syslog file generated in ~3 days from Ubuntu's
`update-notifier` (which embeds a Chromium-based webview). The offending
message:

```
Error reading message from browser: Socket operation on non-socket (88)
```

---

## Prerequisite Concepts

This section explains every concept used in this document. If you
already know these, skip to [Architecture Background](#architecture-background).

### Processes

A **process** is a running instance of a program. Every process has a
**PID** (Process ID) -- a number assigned by the operating system to
identify it. When you open Chrome, it creates multiple processes: one
for the browser UI, one for each tab (called renderers), one for the
GPU, etc.

### fork()

`fork()` is a Linux system call that duplicates the current process.
After a fork, there are two nearly identical processes: the **parent**
(the original) and the **child** (the new copy). The child gets its own
PID but starts with a copy of all the parent's memory. This is how
Chrome creates new renderer processes -- by forking from the zygote.

The key efficiency trick: the memory isn't physically copied. Both
processes share the same physical pages via **copy-on-write (COW)** --
the kernel only makes a real copy of a page when one of the processes
tries to modify it. This saves ~6 MB per renderer process.

### File Descriptors (fds)

A **file descriptor** is a small integer (0, 1, 2, 3, ...) that a
process uses to refer to an open file, socket, pipe, or other I/O
resource. Think of it as a handle or ticket number.

Every process starts with three:
- **fd 0** -- stdin (keyboard input)
- **fd 1** -- stdout (normal output)
- **fd 2** -- stderr (error output)

Additional fds are assigned incrementally: when you open a file, you
get fd 3; open another, fd 4; etc. When you close fd 3, the number
becomes available again -- the next `open()` call will reuse it.

This reuse behavior is critical to this bug: if fd 3 was a socket and
something closes it, the next `open()` call (for any file type) will
get fd 3. Now fd 3 points to a regular file instead of a socket, but
the code still thinks it's a socket.

### Sockets and Unix Domain Sockets

A **socket** is a communication endpoint, like a two-way pipe. Two
processes can send and receive data through a socket.

A **Unix domain socket** is a socket that only works between processes
on the same machine (as opposed to TCP sockets, which work over a
network). They're faster than TCP because the data never leaves the
kernel -- it's just copied between process memory spaces.

**`SOCK_SEQPACKET`** is a socket type that preserves message boundaries
(unlike `SOCK_STREAM` / TCP, where data is a continuous byte stream).
If you send a 100-byte message, the receiver gets exactly 100 bytes
as a single read, not split across multiple reads. The zygote uses
`SOCK_SEQPACKET` because each command from the browser is a discrete
message.

### socketpair()

`socketpair()` creates a pair of connected sockets. Data written to one
end can be read from the other, and vice versa. It's like creating a
pipe, but bidirectional. Chrome uses `socketpair()` to set up the
communication channel between the browser process and the zygote.

### errno

When a system call (like `recvmsg`) fails, it returns -1 and sets a
global variable called **`errno`** to a number indicating what went
wrong. Each number has a name:

- `ENOTSOCK` (88) -- "Not a socket." You tried to do a socket operation
  (like `recvmsg`) on a file descriptor that isn't a socket.
- `EBADF` (9) -- "Bad file descriptor." The fd number doesn't refer to
  any open file/socket.
- `ECONNRESET` (104) -- "Connection reset by peer." The other end of
  the socket closed it abruptly.
- `EINTR` (4) -- "Interrupted." A signal arrived while the call was
  waiting. This is normal and usually means "try again."
- `EAGAIN` (11) -- "Try again." No data is available right now on a
  non-blocking socket.
- `ENOTCONN` (107) -- "Not connected." The socket was disconnected.
- `ENOMEM` (12) -- "Out of memory."

The distinction between retriable and non-retriable errors is central
to this bug:
- **Retriable:** `EINTR`, `EAGAIN` -- temporary conditions, worth
  retrying.
- **Non-retriable:** `ENOTSOCK`, `EBADF`, `ENOTCONN` -- the fd is
  permanently broken, retrying will always fail.

### ppoll() / poll()

`ppoll()` is a system call that **waits** for one or more file
descriptors to become "ready" (i.e. have data to read, or space to
write). It's how the zygote avoids busy-waiting: instead of constantly
checking "is there data? is there data?", it tells the kernel "wake me
up when fd 3 has data."

`ppoll()` fills in a `revents` field on each fd with flags indicating
what happened:

- **`POLLIN`** -- there's data to read (or the fd reached end-of-file).
- **`POLLERR`** -- an error condition occurred on the fd.
- **`POLLNVAL`** -- the fd is not valid (closed or never opened).
- **`POLLHUP`** -- the other end of the connection hung up.

When the fd is broken (closed, or pointing to a non-socket), `ppoll()`
returns **immediately** instead of blocking. This is by design -- the
kernel can't wait for data on a broken fd, so it reports the error
right away. This is what turns the zygote's loop into a spin loop.

### _exit() vs return

`_exit(code)` immediately terminates the process with the given exit
code. It does not return to the caller, does not run destructors, does
not pass Go. Exit code 0 means "clean shutdown"; any other code means
"something went wrong."

`return false` gives control back to the calling function, which can
then decide what to do. In this case, the caller just loops and tries
again.

The bug is that the code uses `return false` (try again) where it
should use `_exit(1)` (give up and die).

### HANDLE_EINTR

A macro used throughout Chromium that wraps system calls to
automatically retry them if they fail with `EINTR`. For example:

```cpp
// Without HANDLE_EINTR:
ssize_t r;
do {
  r = recvmsg(fd, &msg, 0);
} while (r == -1 && errno == EINTR);

// With HANDLE_EINTR (same thing, shorter):
ssize_t r = HANDLE_EINTR(recvmsg(fd, &msg, 0));
```

This means that `EINTR` is **already handled** before the error reaches
`HandleRequestFromBrowser`. Any error that reaches the `if (len == -1)`
check is guaranteed to be something other than `EINTR`.

### Pickling

**Pickling** in Chromium is a way to serialize structured data (integers,
strings, file descriptors) into a flat byte buffer for sending over a
socket, then deserializing it on the other end. It's Chromium's own
lightweight serialization format, used for IPC (Inter-Process
Communication) messages. The zygote receives pickled command messages
from the browser and unpickles them to figure out what to do (fork a
new process, reap a dead child, etc.).

### syslog

**syslog** is the system-wide logging facility on Linux. Processes can
write log messages to it, and they end up in `/var/log/syslog` (or
similar, depending on the distribution). When a systemd-managed process
writes to stderr, systemd captures it and forwards it to the journal,
which rsyslog then writes to the syslog file.

The Chromium `PLOG(ERROR)` macro writes to stderr, which (for
systemd-managed processes) ends up in syslog. When the zygote spins,
every iteration writes a `PLOG(ERROR)` line, flooding syslog.

### Sandboxing

**Sandboxing** restricts what a process can do -- which files it can
access, which system calls it can make, etc. Chrome sandboxes its
renderer processes so that even if a malicious webpage exploits a bug,
the renderer can't read your files or install malware.

On Linux, Chrome uses two sandboxing mechanisms:
- **SUID sandbox** -- uses a setuid binary to set up the sandbox.
- **Namespace sandbox (user namespaces)** -- uses Linux kernel
  namespaces to isolate the process.

The zygote is set up *before* sandboxing happens, so its fd 3 is
established in the unsandboxed parent. Sandbox-related fd shuffling
is one possible cause of fd 3 becoming invalid.

### OOM Killer

The **OOM Killer** (Out-Of-Memory Killer) is a Linux kernel mechanism
that forcibly kills processes when the system runs out of memory. It
picks a process based on heuristics (memory usage, age, priority) and
sends it `SIGKILL`, which cannot be caught or ignored. If the OOM killer
kills the browser process while the zygote is still running, the zygote
may be left with a broken socket.

---

## Architecture Background

### What is the zygote?

On Linux, Chromium uses a [zygote process][zygote-doc] -- a long-lived
process that pre-loads shared libraries and then `fork()`s itself to
create new renderer, GPU, and utility processes. This avoids paying
the cost of dynamic linker relocations (~56ms) and library initialization
(ICU, NSS, V8 snapshots) for every new child process, saving both time
and memory (~6 MB per renderer via copy-on-write pages).

[zygote-doc]: https://chromium.googlesource.com/chromium/src/+/main/docs/linux/zygote.md

The name "zygote" comes from biology -- a zygote is a fertilized cell
that divides to produce new cells. The Chromium zygote similarly
divides (forks) to produce new processes. Android uses the same pattern
for app processes, which is where Chromium borrowed the idea.

### How the zygote communicates with the browser

The browser process and zygote communicate over a `SOCK_SEQPACKET` Unix
domain socket installed at file descriptor 3 (`kZygoteSocketPairFd`,
defined in `content/common/zygote/zygote_commands_linux.h`). The browser
sends commands (fork, reap, get termination status, etc.) as pickled
messages, and the zygote responds on the same socket.

The commands are defined as constants:

| Command | Value | Meaning |
|---------|-------|---------|
| `kZygoteCommandFork` | 0 | Create a new child process |
| `kZygoteCommandReap` | 1 | Clean up a dead child process |
| `kZygoteCommandGetTerminationStatus` | 2 | Check how a child died |
| `kZygoteCommandGetSandboxStatus` | 3 | Report sandbox configuration |
| `kZygoteCommandForkRealPID` | 4 | Internal: send child's real PID |
| `kZygoteCommandReinitializeLogging` | 5 | ChromeOS: switch log file |

### The main loop: `Zygote::ProcessRequests()`

```
content/zygote/zygote_linux.cc, lines 105-172
```

```cpp
bool Zygote::ProcessRequests() {
  // Set up a SIGCHLD handler so we can wait on child processes.
  // The handler itself is a no-op -- we just need SIGCHLD to not
  // be ignored, or waitpid() won't work (POSIX requirement).
  struct sigaction action = {};
  action.sa_handler = &SIGCHLDHandler;
  PCHECK(sigaction(SIGCHLD, &action, nullptr) == 0);

  // Block SIGCHLD except during ppoll, so we only get interrupted
  // when we're actually waiting for events.
  sigset_t sigset;
  sigset_t orig_sigmask;
  PCHECK(sigemptyset(&sigset) == 0);
  PCHECK(sigaddset(&sigset, SIGCHLD) == 0);
  PCHECK(sigprocmask(SIG_BLOCK, &sigset, &orig_sigmask) == 0);

  // ... sandboxing handshake omitted ...

  struct pollfd pfd;
  pfd.fd = kZygoteSocketPairFd;   // fd 3
  pfd.events = POLLIN;            // "wake me when there's data to read"

  struct timespec timeout;
  timeout.tv_sec = 2;
  timeout.tv_nsec = 0;

  for (;;) {
    struct timespec* timeout_ptr = nullptr;
    if (!to_reap_.empty())
      timeout_ptr = &timeout;       // 2-second timeout if children need reaping
    int rc = ppoll(&pfd, 1, timeout_ptr, &ppoll_sigmask);
    PCHECK(rc >= 0 || errno == EINTR);
    ReapChildren();

    if (pfd.revents & POLLIN) {
      // This function call can return multiple times, once per fork().
      if (HandleRequestFromBrowser(kZygoteSocketPairFd)) {
        PCHECK(sigprocmask(SIG_SETMASK, &orig_sigmask, nullptr) == 0);
        return true;   // We are now in a forked child process
      }
    }
  }
  // The loop should not be exited unless a request was successfully processed.
  NOTREACHED();
}
```

The loop blocks on `ppoll()` until the socket has data, then calls
`HandleRequestFromBrowser()`. The return value of `HandleRequestFromBrowser`
has a specific meaning:
- **`true`**: The zygote forked, and we are now executing in the newly
  created child process. Unwind back to `ChromeMain` to start the
  renderer/GPU/utility process.
- **`false`**: We are still in the zygote parent process. Either we
  handled a non-fork request (reap, status query), or an error
  occurred. Keep looping.

### The request handler: `Zygote::HandleRequestFromBrowser()`

```
content/zygote/zygote_linux.cc, lines 230-286
```

```cpp
bool Zygote::HandleRequestFromBrowser(int fd) {
  std::vector<base::ScopedFD> fds;
  uint8_t buf[kZygoteMaxMessageLength];  // 64 KB buffer
  const ssize_t len = base::UnixDomainSocket::RecvMsg(fd, buf, &fds);

  // Case 1: Clean shutdown. The browser closed its end of the socket.
  // Either we got EOF (len == 0) or a connection reset.
  if (len == 0 || (len == -1 && errno == ECONNRESET)) {
    // EOF from the browser. We should die.
    _exit(0);
  }

  // Case 2: Some other error.
  if (len == -1) {
    PLOG(ERROR) << "Error reading message from browser";
    return false;   // <--- THE BUG
  }

  // Case 3: We got a message. Unpickle it and dispatch.
  base::PickleIterator iter = base::PickleIterator::WithData(
      base::span(buf).first(base::checked_cast<size_t>(len)));

  int kind;
  if (iter.ReadInt(&kind)) {
    switch (kind) {
      case kZygoteCommandFork:
        return HandleForkRequest(fd, iter, std::move(fds));
      case kZygoteCommandReap:
        if (!fds.empty()) break;
        HandleReapRequest(fd, iter);
        return false;
      case kZygoteCommandGetTerminationStatus:
        if (!fds.empty()) break;
        HandleGetTerminationStatus(fd, iter);
        return false;
      case kZygoteCommandGetSandboxStatus:
        HandleGetSandboxStatus(fd, iter);
        return false;
      case kZygoteCommandForkRealPID:
        NOTREACHED() << "Unexpected real PID message from browser";
      case kZygoteCommandReinitializeLogging:
        HandleReinitializeLoggingRequest(iter, std::move(fds));
        return false;
      default:
        NOTREACHED();
    }
  }

  LOG(WARNING) << "Error parsing message from browser";
  return false;
}
```

### The socket layer: `UnixDomainSocket::RecvMsg()`

```
base/posix/unix_domain_socket.cc, lines 101-105, 116-212
```

`RecvMsg` is a thin wrapper around `recvmsg(2)` (the Linux system call
for receiving a message from a socket). The wrapper handles ancillary
data (file descriptors passed between processes) and process ID
extraction, but does **no error classification**. On error, `recvmsg`
returns -1 and sets `errno`. The wrapper preserves errno and returns -1
to the caller.

The call chain is:

```
HandleRequestFromBrowser(fd)
  -> UnixDomainSocket::RecvMsg(fd, buf, &fds)
    -> RecvMsgWithPid(fd, buf, &fds, nullptr)
      -> RecvMsgWithFlags(fd, buf, 0, &fds, nullptr)
        -> HANDLE_EINTR(recvmsg(fd, &msg_hdr, flags))
```

`HANDLE_EINTR` automatically retries on `EINTR`, so the only errors
that propagate back up are non-`EINTR` failures.

### All possible errno values from recvmsg on a Unix domain socket

| errno | Value | Meaning | Retriable? | Handled? |
|-------|-------|---------|------------|----------|
| `EINTR` | 4 | Interrupted by signal | Yes | Yes, by `HANDLE_EINTR` |
| `EAGAIN` | 11 | No data (non-blocking mode) | Yes | N/A (socket is blocking) |
| `ECONNRESET` | 104 | Peer closed connection | No | Yes, by `_exit(0)` |
| `ENOTSOCK` | 88 | fd is not a socket | No | **NOT HANDLED** |
| `EBADF` | 9 | fd is closed/invalid | No | **NOT HANDLED** |
| `ENOTCONN` | 107 | Socket not connected | No | **NOT HANDLED** |
| `ENOMEM` | 12 | Out of memory | Unlikely | **NOT HANDLED** |
| `EMSGSIZE` | -- | Message too large | No | **NOT HANDLED** (set by wrapper on `MSG_CTRUNC`) |

---

## The Bug

### Root cause

The error handling in `HandleRequestFromBrowser` has an asymmetry:

1. **`ECONNRESET`** is treated as fatal: the zygote calls `_exit(0)`.
2. **All other errors** (including equally-fatal `ENOTSOCK`, `EBADF`,
   `ENOTCONN`) are logged and then `return false` is executed.

Returning `false` means "I handled this request (or lack thereof),
continue the loop." The caller, `ProcessRequests()`, goes back to
`ppoll()`.

The author of this code probably assumed that `ECONNRESET` was the only
way the socket could fail. They didn't account for the fd being
replaced with a non-socket, or being closed entirely.

### Why it spins

When the file descriptor is invalid (e.g. `ENOTSOCK`), `ppoll()` returns
immediately with `POLLIN` (or `POLLERR`/`POLLNVAL`, both of which
satisfy the `pfd.revents & POLLIN` check on many kernels, or the kernel
may set `POLLIN` alongside `POLLNVAL`). The critical point is that
`ppoll()` **does not block** on a bad fd. This creates a hot loop:

```
Iteration 1:
  ppoll(fd=3, events=POLLIN)
    -> kernel sees fd 3 is /dev/null (always readable)
    -> returns immediately, revents = POLLIN
  HandleRequestFromBrowser(3)
    -> recvmsg(3, ...) on /dev/null
    -> returns -1, errno = ENOTSOCK (88)
    -> PLOG(ERROR) writes "Error reading message from browser: ..."
    -> return false   (meaning: "keep going")

Iteration 2:
  ppoll(fd=3, events=POLLIN)
    -> returns immediately again
  HandleRequestFromBrowser(3)
    -> recvmsg(3, ...) -> -1, ENOTSOCK
    -> PLOG(ERROR)
    -> return false

Iteration 3:
  ... same thing ...

(repeats millions of times per second, forever)
```

Each iteration takes microseconds because nothing blocks. The CPU runs
at full speed executing this loop, and each iteration writes ~120 bytes
to syslog.

### Observed behavior

At CPU speed (millions of iterations per second), this generates:

- Thousands of log lines per second
- Hundreds of megabytes of log data per hour
- **Hundreds of gigabytes** of log data over days
- 100% usage of one CPU core

The process never exits and never recovers. The only way to stop it is
to kill the process externally.

### How the fd becomes invalid

The exact trigger depends on the embedding application. Observed
scenarios include:

1. **Embedded Chromium webviews** (like Ubuntu's `update-notifier`): The
   host process may close or reassign the zygote's socket fd during
   lifecycle events (restart, crash recovery, OOM kill of the browser
   process).

2. **Process migration / fd table corruption**: If the browser process
   exits abnormally without cleanly closing the socket, the kernel may
   not deliver `ECONNRESET` -- especially if the fd has been reassigned
   to a non-socket file type.

3. **Sandbox-related fd shuffling**: The zygote's fd 3 is set up before
   sandboxing. Certain sandbox configurations or helper processes may
   inadvertently close or overwrite it.

In the observed case, the error was `ENOTSOCK (88)`, meaning fd 3 still
existed as a valid file descriptor but was no longer a socket (likely
reassigned to a regular file or pipe). This is the worst variant: the
fd is "valid" enough that the kernel doesn't report `EBADF`, but it's
not a socket, so `recvmsg` fails. And because it's a valid fd pointing
to something like `/dev/null`, `ppoll()` happily reports it as readable.

---

## Analysis of `ppoll` Behavior on Bad File Descriptors

Per POSIX and the Linux `poll(2)` man page:

> If the value of fd is less than 0, events shall be ignored, and
> revents shall be set to 0 in that entry on return from poll().

However, when fd is a **valid file descriptor that is not a socket** (as
in the `ENOTSOCK` case), `ppoll` treats it as a regular fd and may
return `POLLIN` if the underlying file object reports readability (which
many non-socket fd types do unconditionally -- `/dev/null`, for example,
is always "readable"). When fd is entirely invalid (`EBADF`), Linux sets
`POLLNVAL` in `revents`.

The check in `ProcessRequests()` is:

```cpp
if (pfd.revents & POLLIN) {
```

This uses bitwise AND, meaning it checks if the `POLLIN` bit is set
**regardless of what other bits are set**. Even if `POLLNVAL` or
`POLLERR` is also set, the condition is true as long as `POLLIN` is
present.

On a bad fd:
- If `POLLNVAL` is set **without** `POLLIN`, the `POLLIN` check is
  false. But the outer `for (;;)` loop still re-invokes `ppoll()`
  immediately. Since `POLLNVAL` makes `ppoll()` return immediately
  with `rc >= 0`, the loop spins on `ppoll()` itself.
- If `POLLIN` is set (common when fd points to a non-socket like
  `/dev/null`), the full spin path fires: `ppoll` -> `HandleRequestFromBrowser`
  -> `RecvMsg` fails -> `PLOG(ERROR)` -> `return false` -> `ppoll`.

Either way, the process enters an unblockable loop.

---

## Proposed Fix

### Option A: Treat all `RecvMsg` errors as fatal (recommended)

The zygote's only purpose is to service requests from the browser over
this socket. If the socket is broken for any reason, there is no
recovery path -- the zygote cannot re-establish the connection. It
cannot ask the browser for a new socket. It cannot fix the fd. All it
can do is sit there and fail forever.

```cpp
bool Zygote::HandleRequestFromBrowser(int fd) {
  std::vector<base::ScopedFD> fds;
  uint8_t buf[kZygoteMaxMessageLength];
  const ssize_t len = base::UnixDomainSocket::RecvMsg(fd, buf, &fds);

  if (len == 0 || (len == -1 && errno == ECONNRESET)) {
    // EOF from the browser. We should die.
    _exit(0);
  }

  if (len == -1) {
    PLOG(ERROR) << "Error reading message from browser";
    _exit(1);   // Changed: was `return false`
  }

  // ... rest unchanged ...
}
```

**Rationale:** The socket to the browser is the zygote's sole reason for
existing. If `RecvMsg` fails with any error other than `EINTR` (which is
already handled internally by `HANDLE_EINTR`), the socket is
irrecoverably broken. Continuing to loop is never correct. The existing
`ECONNRESET` check already establishes this principle; it simply doesn't
cover all the fatal cases.

**Exit code:** Using `_exit(1)` (rather than `_exit(0)` like the
`ECONNRESET` path) distinguishes an unexpected error from a clean
shutdown. Exit code 0 means "normal shutdown, the browser told me to
stop." Exit code 1 means "something went wrong with the socket." This
distinction helps in debugging and crash reporting.

**Risk assessment:** Very low. The only errno values reaching this code
path are non-`EINTR` errors on a Unix domain socket. Every single one
is non-retriable in the zygote's context:

- `ENOTSOCK` -- fd is not a socket. Will never become a socket again.
- `EBADF` -- fd is closed. Will never reopen itself.
- `ENOTCONN` -- socket disconnected. Cannot reconnect.
- `ENOMEM` -- system out of memory. Spinning in a loop will not free
  memory; exiting will.
- `EMSGSIZE` -- set by `RecvMsg` itself when `MSG_CTRUNC` (control
  message truncation) is received. This indicates corrupted data.
- `EAGAIN` -- only possible if the socket were set to `O_NONBLOCK`,
  which it is not (the zygote uses blocking I/O via `ppoll`). Cannot
  reach this code path.

### Option B: Classify errors explicitly (more conservative)

If reviewers prefer keeping `return false` as a possibility for some
hypothetical future retriable error:

```cpp
if (len == -1) {
  PLOG(ERROR) << "Error reading message from browser";
  // Fatal socket errors: the browser connection is irrecoverably lost.
  if (errno == ENOTSOCK || errno == EBADF || errno == ENOTCONN ||
      errno == ENOMEM || errno == EMSGSIZE) {
    _exit(1);
  }
  return false;
}
```

**Pros:** Explicitly documents which errors are considered fatal. A
reviewer can see the complete list and evaluate each one.

**Cons:** The allowlist approach risks missing a future fatal errno.
And there is no known retriable errno that can reach this point (since
`EINTR` is handled by `HANDLE_EINTR` and `EAGAIN` cannot occur on a
blocking socket), making the `return false` path dead code that can
never execute.

### Option C: Add `POLLNVAL`/`POLLERR` handling in `ProcessRequests()` (defense-in-depth)

As an additional safeguard, the main loop could also check for error
conditions from `ppoll` **before** attempting to read from the socket:

```cpp
if (pfd.revents & (POLLNVAL | POLLERR)) {
  LOG(ERROR) << "Zygote socket error, revents=" << pfd.revents;
  _exit(1);
}
if (pfd.revents & POLLIN) {
  if (HandleRequestFromBrowser(kZygoteSocketPairFd)) {
    // ...
  }
}
```

This catches the `EBADF` case at the `ppoll` level, before `recvmsg`
is even called. It also catches cases where the kernel reports a socket
error via `POLLERR` without setting `POLLIN`.

This is recommended as a **companion** to Option A, not a replacement.
Option A catches the `ENOTSOCK` case (where `ppoll` returns `POLLIN`
because the fd is a valid non-socket). Option C catches the `EBADF`
case (where `ppoll` returns `POLLNVAL` because the fd is invalid).
Together they cover all failure modes.

---

## Recommended Approach

**Option A + Option C together.** Option A is the minimal correct fix
for the observed bug. Option C adds defense-in-depth at the `ppoll`
level. Together they ensure the zygote exits cleanly regardless of
which layer first detects the broken socket.

The combined diff is approximately 6 lines of new code.

---

## Testing Strategy

See [chromium-zygote-testing.md](chromium-zygote-testing.md) for the
full testing plan including manual reproduction steps, automated test
code, and the test matrix.

### Quick summary

| Scenario | Before fix | After fix |
|----------|-----------|-----------|
| `ENOTSOCK` on fd 3 | Spin loop forever, syslog flood | One log line, `_exit(1)` |
| `EBADF` on fd 3 | Spin loop forever, syslog flood | One log line, `_exit(1)` |
| `ECONNRESET` | Clean `_exit(0)` | Unchanged |
| EOF (browser closes socket) | Clean `_exit(0)` | Unchanged |
| Normal message | Process and respond | Unchanged |

---

## Files to Modify

| File | Change |
|------|--------|
| `content/zygote/zygote_linux.cc` | `HandleRequestFromBrowser` (line 245): change `return false` to `_exit(1)` on `RecvMsg` failure. `ProcessRequests` (around line 162): add `POLLNVAL`/`POLLERR` check before the `POLLIN` check. |

---

## Who Is Affected

### Direct impact

Any Linux system running a Chromium-based application where the host
process can die abnormally:

- **Ubuntu's `update-notifier`**: Ships on every default Ubuntu desktop
  installation. Uses an embedded Chromium webview. Known to trigger this
  bug.
- **Electron apps**: Electron is a framework for building desktop apps
  using Chromium (VS Code, Slack, Discord, etc.). Any Electron app that
  crashes in the right way could leave a spinning zygote.
- **CEF (Chromium Embedded Framework) apps**: Similar to Electron but
  lower-level. Used by game launchers, media players, etc.

### Stealth factor

The bug is likely underreported because:

1. The zygote is a background process. Users don't know it exists.
2. The symptom is "disk is full" or "system is slow," which users
   blame on other things.
3. The fix (kill the process, delete the log) doesn't require
   understanding the root cause.
4. Most users who hit this will never file a Chromium bug about it.

---

## References

- [Chromium Zygote Design Doc](https://chromium.googlesource.com/chromium/src/+/main/docs/linux/zygote.md)
- [Sandbox IPC Design Doc](https://chromium.googlesource.com/chromium/src/+/main/docs/linux/sandbox_ipc.md)
- `content/zygote/zygote_linux.cc` -- Zygote implementation
- `content/zygote/zygote_linux.h` -- Zygote class definition
- `base/posix/unix_domain_socket.cc` -- `RecvMsg` implementation
- `content/common/zygote/zygote_commands_linux.h` -- Protocol constants
- `poll(2)` man page -- `POLLNVAL` / `POLLERR` semantics
- `recvmsg(2)` man page -- errno semantics for Unix domain sockets
