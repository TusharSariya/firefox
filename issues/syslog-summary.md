# Syslog.1 Summary (Mar 4 - Mar 8, 2026)

**File:** `/var/log/syslog.1`
**Size:** 313 GB
**Period:** 2026-03-04 04:51 to 2026-03-08 00:00

## Timeline

| Timestamp | Event |
|-----------|-------|
| Mar 4, 04:51 | System boot. Normal kernel, systemd, NVIDIA GPU initialization. |
| Mar 4, 14:10:52 | `update-notifier` launched by gnome-session. |
| Mar 4, 14:10:58 | Zygote spin loop begins. The `update-notifier` Chromium zygote process loses its browser socket (fd becomes non-socket) and enters an infinite error loop. |
| Mar 4, 14:10 - Mar 7, ~23:50 | ~313 GB of identical error lines written at CPU speed. |
| Mar 7, various | Chrome WebRTC errors appear (2/sec during a call). |
| Mar 8, 00:00 | logrotate runs, rotates syslog, normal CUPS/dpkg maintenance. |

## Content Breakdown

### ~99.99% -- update-notifier zygote spin loop (~313 GB)

Billions of repetitions of a single line:

```
update-notifier.desktop[124759]: [124759:0100/000000.XXXXXX:ERROR:content/zygote/zygote_linux.cc:245]
  Error reading message from browser: Socket operation on non-socket (88)
```

**Root cause:** Chromium's `Zygote::HandleRequestFromBrowser()` does not
exit on non-retriable socket errors like `ENOTSOCK`. It logs the error
and returns to the main loop, which calls `ppoll()` on the bad fd,
which returns immediately, creating an unblockable spin loop. See
[chromium-zygote-spin-loop.md](chromium-zygote-spin-loop.md) for full
analysis.

### ~0.01% -- Chrome WebRTC errors

```
google-chrome.desktop[1056432]: [1288156:39:...ERROR:third_party/webrtc/media/engine/webrtc_voice_engine.cc:2875]
  Attempting to get contributing sources for SSRC:XXXXXXXXX which doesn't exist.
```

One line every 500ms during an active audio/video session. Harmless but
noisy.

Occasional OpenH264 framerate mismatch warnings mixed in:

```
google-chrome.desktop[1056432]: [OpenH264] Warning:Actual input framerate 23.76
  is different from framerate in setting 30.000000
```

### Trace -- Normal system activity (~3 MB)

- **Kernel:** module loading (lp, ppdev, parport_pc, msr), NVIDIA GPU init
- **systemd:** service lifecycle (keyboard-setup, sysctl, journal-flush, swap)
- **AppArmor:** snap firmware-updater denied read on `/proc/sys/vm/max_map_count`
- **whoopsie:** crash report submission (started and immediately deactivated)
- **logrotate:** ran at midnight Mar 8, rotated syslog, HUPed rsyslogd
- **CUPS:** restarted at midnight, AppArmor denied `net_admin` capability
- **dpkg:** daily database backup completed
