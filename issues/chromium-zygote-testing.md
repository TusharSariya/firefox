# Testing the Zygote Spin Loop Fix

## Overview

The bug is in `content/zygote/zygote_linux.cc`. When `RecvMsg` fails
with a non-retriable error (e.g. `ENOTSOCK`), the zygote should exit
instead of spinning. Testing this requires simulating a broken socket
fd and verifying the process exits cleanly.

The core challenge: the functions under test call `_exit()` directly,
so they must always be tested in a forked child process. You cannot
call them in-process or they'll kill the test runner.

## 1. Manual Reproduction (No Build Required)

This is useful for confirming the bug exists before writing any code,
and for verifying the fix works after building.

### Prerequisites

- A running Chrome or Chromium instance on Linux
- `gdb` installed (`sudo apt install gdb`)
- Two terminal windows

### Steps

#### Terminal 1: Identify the zygote process

```bash
pgrep -af 'chrome.*zygote'
```

This should show one or more processes with `--type=zygote`. Note the
PID of the main zygote (usually the first one).

#### Terminal 1: Verify fd 3 is the browser socket

```bash
ls -l /proc/<zygote_pid>/fd/3
# Should show: socket:[XXXXX]
```

#### Terminal 1: Break the socket

Use gdb to close fd 3 and reopen it as `/dev/null` (a non-socket):

```bash
sudo gdb -p <zygote_pid> -batch \
  -ex 'call (int)close(3)' \
  -ex 'call (int)open("/dev/null", 0)' \
  -ex 'detach'
```

After `close(3)`, the next `open()` will reuse fd 3 (lowest available),
so fd 3 is now `/dev/null` instead of a socket.

#### Terminal 2: Observe the behavior

**Before fix:**

```bash
# CPU usage -- should spike to 100%
top -p <zygote_pid>

# Log flood -- thousands of lines per second
tail -f /var/log/syslog | grep zygote
```

You'll see:
```
Error reading message from browser: Socket operation on non-socket (88)
Error reading message from browser: Socket operation on non-socket (88)
Error reading message from browser: Socket operation on non-socket (88)
...
```

The process never exits. You'll have to `kill <zygote_pid>` manually.

**After fix:**

```bash
# The process should exit immediately
ps -p <zygote_pid>
# Should show: no process found

# Check the log -- should have exactly one error line
grep zygote /var/log/syslog | tail -5
```

### Testing EBADF separately

Instead of replacing fd 3 with `/dev/null`, just close it:

```bash
sudo gdb -p <zygote_pid> -batch \
  -ex 'call (int)close(3)' \
  -ex 'detach'
```

This produces `EBADF` instead of `ENOTSOCK`. Before the fix, the
behavior is the same spin loop (ppoll returns `POLLNVAL` on a closed
fd, the outer loop never blocks). After the fix, the `POLLNVAL` check
in `ProcessRequests()` catches it.

### Testing normal shutdown (regression check)

Just close Chrome normally. The zygote should exit with code 0 via the
existing `ECONNRESET` / EOF path. Verify this still works after the fix:

```bash
# Start Chrome, then close all windows
google-chrome &
# Close it via the UI or:
pkill -TERM chrome

# Check exit code of the zygote (if you captured it)
# Or just verify no error lines in syslog
grep -c "Error reading message from browser" /var/log/syslog
# Should be 0
```

## 2. Automated Testing (With a Chromium Build)

### Background: testing _exit() code paths

The functions under test (`HandleRequestFromBrowser`,
`ProcessRequests`) call `_exit()` directly on fatal errors. This means:

- You **cannot** call them in the test runner process.
- You **must** fork a child, run the code there, and check the child's
  exit status from the parent.

Chromium provides infrastructure for this pattern:

- `MULTIPROCESS_TEST_MAIN(name)` -- defines an entry point for a child
  test process
- `base::SpawnMultiProcessTestChild()` -- launches it
- `base::WaitForMultiprocessTestChildExit()` -- waits and captures exit
  code

### Test file location

The test should live alongside the existing zygote tests:

```
content/zygote/zygote_linux_unittest.cc  (new file)
```

Or added to an existing test file if one covers this area. Check:

```bash
find content/zygote -name '*test*' -o -name '*unittest*'
```

### Test: ENOTSOCK causes exit

```cpp
#include <sys/socket.h>
#include <sys/types.h>
#include <sys/wait.h>
#include <fcntl.h>
#include <unistd.h>

#include "base/posix/unix_domain_socket.h"
#include "content/common/zygote/zygote_commands_linux.h"
#include "testing/gtest/include/gtest/gtest.h"

namespace content {

// Test that HandleRequestFromBrowser exits on ENOTSOCK instead of spinning.
//
// We must fork because HandleRequestFromBrowser calls _exit() on fatal
// errors, which would kill the test runner.
TEST(ZygoteErrorHandlingTest, ExitsOnENOTSOCK) {
  pid_t pid = fork();
  ASSERT_NE(-1, pid);

  if (pid == 0) {
    // Child process: simulate a zygote with a broken socket.

    // Open /dev/null -- this is not a socket, so recvmsg will fail
    // with ENOTSOCK.
    int fd = open("/dev/null", O_RDONLY);
    if (fd < 0) {
      _exit(99);
    }

    // Create a minimal Zygote and call HandleRequestFromBrowser.
    // After the fix, this should _exit(1).
    std::vector<std::unique_ptr<ZygoteForkDelegate>> helpers;
    base::GlobalDescriptors::Descriptor ipc_backchannel(0, -1);
    Zygote zygote(0, std::move(helpers), ipc_backchannel);

    // This should call _exit(1) and never return.
    zygote.HandleRequestFromBrowser(fd);

    // If we reach here, the fix is broken -- the function returned
    // instead of exiting.
    _exit(99);
  }

  // Parent process: wait for child and check exit code.
  int status;
  ASSERT_EQ(pid, waitpid(pid, &status, 0));
  ASSERT_TRUE(WIFEXITED(status));
  EXPECT_EQ(1, WEXITSTATUS(status))
      << "Expected zygote to _exit(1) on ENOTSOCK, but got exit code "
      << WEXITSTATUS(status);
}

// Test that HandleRequestFromBrowser exits on EBADF.
TEST(ZygoteErrorHandlingTest, ExitsOnEBADF) {
  pid_t pid = fork();
  ASSERT_NE(-1, pid);

  if (pid == 0) {
    // Use a guaranteed-invalid fd.
    int bad_fd = 9999;

    std::vector<std::unique_ptr<ZygoteForkDelegate>> helpers;
    base::GlobalDescriptors::Descriptor ipc_backchannel(0, -1);
    Zygote zygote(0, std::move(helpers), ipc_backchannel);

    zygote.HandleRequestFromBrowser(bad_fd);
    _exit(99);
  }

  int status;
  ASSERT_EQ(pid, waitpid(pid, &status, 0));
  ASSERT_TRUE(WIFEXITED(status));
  EXPECT_EQ(1, WEXITSTATUS(status))
      << "Expected zygote to _exit(1) on EBADF, but got exit code "
      << WEXITSTATUS(status);
}

// Regression test: ECONNRESET still causes clean exit(0).
TEST(ZygoteErrorHandlingTest, ExitsCleanlyOnECONNRESET) {
  int sv[2];
  ASSERT_EQ(0, socketpair(AF_UNIX, SOCK_SEQPACKET, 0, sv));

  pid_t pid = fork();
  ASSERT_NE(-1, pid);

  if (pid == 0) {
    close(sv[1]);  // Close the "browser" end.

    // Reading from sv[0] with the other end closed should produce
    // either EOF (len == 0) or ECONNRESET, both of which trigger
    // _exit(0) in the existing code.
    std::vector<std::unique_ptr<ZygoteForkDelegate>> helpers;
    base::GlobalDescriptors::Descriptor ipc_backchannel(0, -1);
    Zygote zygote(0, std::move(helpers), ipc_backchannel);

    zygote.HandleRequestFromBrowser(sv[0]);
    _exit(99);
  }

  close(sv[0]);
  close(sv[1]);

  int status;
  ASSERT_EQ(pid, waitpid(pid, &status, 0));
  ASSERT_TRUE(WIFEXITED(status));
  EXPECT_EQ(0, WEXITSTATUS(status))
      << "Expected clean _exit(0) on ECONNRESET/EOF, but got exit code "
      << WEXITSTATUS(status);
}

}  // namespace content
```

### Test: POLLNVAL defense-in-depth

This tests the `ProcessRequests()` change (Option C from the fix):

```cpp
// Test that ProcessRequests exits when ppoll reports POLLNVAL.
TEST(ZygoteErrorHandlingTest, ProcessRequestsExitsOnPOLLNVAL) {
  pid_t pid = fork();
  ASSERT_NE(-1, pid);

  if (pid == 0) {
    // Close kZygoteSocketPairFd (fd 3) so ppoll gets POLLNVAL.
    close(kZygoteSocketPairFd);

    std::vector<std::unique_ptr<ZygoteForkDelegate>> helpers;
    base::GlobalDescriptors::Descriptor ipc_backchannel(0, -1);
    Zygote zygote(0, std::move(helpers), ipc_backchannel);

    // Should hit POLLNVAL on fd 3 and _exit(1).
    zygote.ProcessRequests();
    _exit(99);
  }

  int status;
  ASSERT_EQ(pid, waitpid(pid, &status, 0));
  ASSERT_TRUE(WIFEXITED(status));
  EXPECT_EQ(1, WEXITSTATUS(status))
      << "Expected _exit(1) on POLLNVAL, but got exit code "
      << WEXITSTATUS(status);
}
```

### Practical note on Zygote construction

The `Zygote` constructor takes sandbox flags, fork delegate helpers, and
an IPC backchannel descriptor. For error-path testing, the exact values
don't matter -- the error occurs before any of these are used. If the
constructor or `HandleRequestFromBrowser` is private/protected, you may
need to either:

- Add `FRIEND_TEST(ZygoteErrorHandlingTest, ExitsOnENOTSOCK)` to the
  class declaration in `zygote_linux.h`
- Or use Chromium's `MULTIPROCESS_TEST_MAIN` pattern instead of raw
  `fork()` to set up the child process through the normal zygote
  initialization path

### BUILD.gn changes

Add the test to the appropriate build target. Look for existing test
targets in `content/zygote/BUILD.gn` or `content/BUILD.gn`:

```gn
test("content_unittests") {
  sources += [
    "zygote/zygote_linux_unittest.cc",
  ]
}
```

## 3. Test Matrix

| Scenario | fd state | errno | ppoll returns | Expected (before fix) | Expected (after fix) |
|----------|----------|-------|---------------|----------------------|---------------------|
| ENOTSOCK | /dev/null on fd 3 | 88 | POLLIN | Spin loop, log flood | _exit(1), one log line |
| EBADF | fd 3 closed | 9 | POLLNVAL | Spin loop, log flood | _exit(1), one log line |
| ENOTCONN | disconnected socket | 107 | POLLIN/POLLERR | Spin loop, log flood | _exit(1), one log line |
| ECONNRESET | peer closed socket | 104 | POLLIN | _exit(0) | _exit(0) (unchanged) |
| EOF | peer closed cleanly | n/a (len=0) | POLLIN | _exit(0) | _exit(0) (unchanged) |
| Normal message | valid socket | n/a | POLLIN | Process message | Process message (unchanged) |

## 4. Running the Tests

### Build

```bash
# Build the test target (adjust based on where the test lives)
autoninja -C out/Default content_unittests
```

### Run

```bash
# Run just the zygote error handling tests
out/Default/content_unittests \
  --gtest_filter='ZygoteErrorHandlingTest.*'
```

### On the CI (Chromium trybots)

```bash
git cl try -b linux-rel
```

This runs the full test suite on Linux. The new tests will be picked up
automatically if they're in a target that's already built by the bots.

## 5. Observing the Bug Without gdb

If you don't have gdb or root access, you can trigger the bug through
Ubuntu's `update-notifier` (which embeds Chromium and is known to hit
this):

1. Install `update-notifier` if not already present.
2. Log in to a GNOME session (it starts automatically).
3. Wait for it to crash or force-kill its browser process:
   ```bash
   # Find the update-notifier processes
   pgrep -af update-notifier
   # Kill the main process but leave the zygote alive
   kill <main_pid>
   ```
4. Monitor syslog:
   ```bash
   tail -f /var/log/syslog | grep -c "Error reading"
   ```
   If the count grows rapidly, the bug is active.

This is less reliable than the gdb method since the exact conditions
that orphan the zygote depend on timing and process lifecycle.

## 6. Checking for Spin Loop vs Clean Exit

A simple way to verify the fix without reading logs:

```bash
# Before triggering the error, record the zygote PID
ZYGOTE_PID=$(pgrep -f 'chrome.*--type=zygote' | head -1)

# Trigger the error (via gdb method above)
# ...

# Wait 1 second, then check if the process is gone
sleep 1
if kill -0 $ZYGOTE_PID 2>/dev/null; then
  echo "FAIL: zygote is still running (spinning)"
else
  echo "PASS: zygote exited"
fi
```
