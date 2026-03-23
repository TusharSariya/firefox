# Firefox Performance Bugs — Tractable & Educational

Curated list of open Firefox performance bugs that are tractable for an outside contributor and teach meaningful concepts about browser/computer performance.

---

## 1. Quadratic teardown with large SVG/icon pages

**[Bug 1938809](https://bugzilla.mozilla.org/show_bug.cgi?id=1938809)** — Page can spend 12 seconds around CC on a page with large number of images/icons/SVGs

**Component:** Performance: General | **Unassigned** | **Root cause identified**

A page loading thousands of SVG icons spends 12 seconds in cycle collection teardown. Three separate O(n²) patterns were identified: pref callback removal from an unsorted linked list, observer service removal from an unsorted array, and style sheet cleanup doing linear scans.

**What you'd learn:** How algorithmic complexity hides in real systems. You'd touch the observer service, presshell lifecycle, and pref system — three foundational Gecko subsystems. The fix is conceptually simple (use hashed containers or removal handles) but requires careful integration.

**Why tractable:** Root cause is fully diagnosed with three discrete, localized fixes. No assignee. No patch submitted.

---

## 2. Use Linux memory PSI to inform tab unloading

**[Bug 1982423](https://bugzilla.mozilla.org/show_bug.cgi?id=1982423)** — Incorporate Linux memory PSI on tab unloading

**Component:** Performance: Memory | **Unassigned** | **All dependencies resolved**

Linux's Pressure Stall Information (`/proc/pressure/memory`) reports what fraction of time processes spend stalled on memory. Firefox should use this signal to decide when to unload tabs. The groundwork (4 dependency bugs) is already landed.

**What you'd learn:** Linux kernel memory pressure interfaces, Firefox's tab unloading heuristics, and how browsers make resource-management decisions under pressure. A real systems programming problem.

**Why tractable:** Narrow scope (Linux only), clean enhancement, dependencies resolved, unassigned.

---

## 3. Bind TaskController threads on big.LITTLE CPUs

**[Bug 1903039](https://bugzilla.mozilla.org/show_bug.cgi?id=1903039)** — Consider binding taskcontroller threads on heterogeneous systems

**Component:** Performance Engineering | **Unassigned** | **Prototype exists**

On heterogeneous ARM systems (Pixel 5/6, Galaxy S21), important work can get scheduled on efficiency cores. A prototype binding threads to performance cores showed a 2-4% Speedometer 3 improvement. Two approaches are laid out: direct affinity masks vs. Android 12+ `PerformanceHintManager`.

**What you'd learn:** CPU scheduling on heterogeneous architectures, thread affinity, how browsers interact with OS schedulers, and Android platform APIs. This is the kind of systems knowledge that transfers broadly.

**Why tractable:** Clear approaches documented, prototype data exists, core configurations for test devices listed, unassigned.

---

## 4. Slow-script notification creates feedback loop via resize events

**[Bug 1750463](https://bugzilla.mozilla.org/show_bug.cgi?id=1750463)** — "This page is slowing down your browser" notifications cause resize events, which can hang slow-to-layout pages

**Component:** Performance: Responsiveness | **Unassigned** | **Deeply analyzed, 18 comments**

When Firefox shows "This page is slowing down your browser," it resizes the viewport. If the page has slow resize handlers, this triggers another slow-script warning, creating a ping-pong loop. Minimal testcase provided. Two approaches debated over 18 comments by Mozilla engineers (overlay vs. suppress resize), with tradeoffs documented.

**What you'd learn:** Feedback loops in UI systems, browser chrome layout, the tension between correctness (resize events should fire) and pragmatism (don't make things worse). A great "systems thinking" bug.

**Why tractable:** Minimal repro, root cause proven, approaches documented, unassigned for 4+ years. Fix is in Firefox chrome UI, not deep engine code.

---

## 5. Firefox keeps 1ms timer resolution when idle (Windows, Nightly)

**[Bug 1862539](https://bugzilla.mozilla.org/show_bug.cgi?id=1862539)** — Firefox wakes up the system more than Chrome on Windows

**Component:** Performance Engineering | **Unassigned** | **Clear direction**

After page load, Chrome drops its Windows timer resolution back to ~15ms. Firefox Nightly keeps it at 1ms, wasting power. A Mozilla engineer identified the fix: implement Chrome-like "page settled" heuristics (no loading, no animations, no active scripts → drop to low-res timers).

**What you'd learn:** Windows timer resolution APIs (`timeBeginPeriod`/`timeEndPeriod`), power management tradeoffs, idle detection heuristics. Directly relevant to understanding how browsers balance responsiveness vs. power consumption.

**Why tractable:** Behind a Nightly-only pref, so low risk. Clear technical direction documented in comments. No assignee.

---

## 6. 50% more soft page faults than Chrome on Speedometer 2

**[Bug 1805255](https://bugzilla.mozilla.org/show_bug.cgi?id=1805255)** — Firefox has 50% more soft page faults than Chrome running Speedometer 2

**Component:** Performance: General | **Unassigned** | **Partially investigated**

Firefox generates ~30k soft page faults/sec vs Chrome's ~20k during Speedometer 2 on Windows. Initial profiling with `xperf` identified excessive VirtualAlloc/VirtualFree cycling. A Mozilla engineer suggested "our page caches are tiny" as a possible cause.

**What you'd learn:** Virtual memory, demand-zero page faults, memory allocator behavior (mozjemalloc), and how to use Windows performance tracing tools (xperf/WPA). Deep systems programming territory.

**Why tractable-ish:** The investigation is started but stalled. Profiler links and xperf methodology are documented. You'd pick up where they left off. Harder than the others but teaches the most about low-level performance.

---

## 7. Native Wayland loads DOM significantly slower than XWayland

**[Bug 1861856](https://bugzilla.mozilla.org/show_bug.cgi?id=1861856)** — Native Wayland loads the DOM A LOT slower than XWayland

**Component:** Performance: Startup | **Unassigned** | **Profiler data attached**

Google.com loads in 0.17-0.22s under XWayland but 0.3-0.6s under native Wayland. Chrome shows no such regression. Profiler data and about:support are attached but no root cause analysis has been done.

**What you'd learn:** Linux display server architecture (Wayland vs X11), the GTK widget backend in Gecko, and how graphics pipeline differences affect page rendering. You'd be doing the investigation from scratch.

**Why tractable:** Clear repro (just toggle `MOZ_ENABLE_WAYLAND`), profiler data provided, and the comparison methodology is clean. The investigation work is the contribution.

---

## 8. AvlTree improvements in SpiderMonkey JIT

**[Bug 1941608](https://bugzilla.mozilla.org/show_bug.cgi?id=1941608)** — Explore AvlTree improvements

**Component:** Performance Engineering | **Assigned to jlink** | **Active discussion**

During Ion compilation on ARM, too much time is spent in tree lookups due to cache misses and branch mispredictions. Julian Seward proposed switching to index-based storage or B-Trees, and possibly a forward-walking algorithm for LiveRange intersection.

**What you'd learn:** Data structure optimization for real hardware (cache lines, branch prediction), JIT compiler internals, register allocation. A linked WebKit PR shows cross-engine awareness of the problem.

**Why included despite having an assignee:** The discussion is open-ended and the direction is still debated. Alternative approaches (B-Tree, forward-walking) could be prototyped independently. Ask first on the bug before starting.

---

## Recommendation

If picking one to start with: **Bug 1938809** (quadratic SVG teardown). The root cause is fully diagnosed, the fixes are discrete and algorithmic, you'd touch three different Gecko subsystems, and the performance impact is visually dramatic (12 seconds → should be near-instant).
