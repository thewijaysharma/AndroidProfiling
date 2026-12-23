# Android Performance Mastery — Curriculum (8 weeks)

> Goal: to diagnose and fix performance problems on Android the way a senior engineer does: from a trace,
> with numbers, and with a regression test that keeps the fix in place.

**Pace:** 8 weeks at about 8–10 hrs/week. Module `Mw.n` = week *w*, lesson *n*.
**Device:** use a **physical, mid/low-end Android phone** (Android 12+ preferred, so FrameTimeline works). Emulator timings mean nothing for performance work.

---

## How every module works (the loop)

| Step | What you do |
|---|---|
| 1. **Concept** | I explain how the system works underneath (Choreographer, ART, Binder, etc.) |
| 2. **Break it** | We add a deliberate, realistic performance bug to the lab app |
| 3. **Measure** | You record a trace and find the bug *from the trace alone*, before looking at the code |
| 4. **Fix** | You fix it; I review the fix as I would in a code review |
| 5. **Prove it** | A Macrobenchmark/JankStats number shows the before and after |
| 6. **Senior takeaways** | Lesser-known facts plus one design or interview question to answer in your own words |

🔎 = a lesser-known fact or scenario that many Android developers have not seen.
Articles and blog posts: I summarize the relevant points inside each lesson (fetched when we get there), so no separate reading time is planned.

---

## The lab app: `PerfLab`

One app with several **Labs**. Each Lab is a screen with a **Broken ⇄ Fixed** toggle, so you can trace both versions back to back.

```
LearnProfiling/
├── app/                 # PerfLab: home list → Lab screens (Compose + XML)
│   ├── labs/compose/    # recomposition, stability, lazy lists, phases
│   ├── labs/views/      # RecyclerView, layouts, overdraw
│   ├── labs/anr/        # main-thread blockers, locks, binder, SharedPreferences
│   └── labs/pageload/   # fake feed: network → parse → render, with latency knobs
├── macrobenchmark/      # startup, scroll and page-load benchmarks
├── baselineprofile/     # Baseline + Startup profile generator
└── notes/               # your write-ups per module (trace screenshots, SQL queries, findings)
```

A `benchmark` build type (`initWith(release)`, non-debuggable, `<profileable android:shell="true"/>`) is used for **all** measurements.

---

## Week 1 — Foundations + first traces

**M1.1 Project setup**
- Git init, update dependencies (the template's Compose BOM, lifecycle and activity versions are old), add the `benchmark` build type and the `macrobenchmark` module, and create the PerfLab home screen.

**M1.2 How a frame is made**
- Vsync → `Choreographer#doFrame` (input → animation → traversal: measure/layout/draw) → **RenderThread** (`syncFrameState`, `DrawFrame`) → `queueBuffer` → **SurfaceFlinger** → display.
- Frame deadlines at 60/90/120 Hz (16.6 / 11.1 / 8.3 ms). What Play calls *slow* frames versus *frozen* frames (>700 ms).
- 🔎 A long `dequeueBuffer` on RenderThread usually means GPU or SurfaceFlinger backpressure, not slow app code.

**M1.3 How your code runs: ART**
- Interpreter → JIT → AOT (dex2oat), cloud profiles, Baseline Profiles, class loading and verification.
- 🔎 `debuggable=true` puts ART into a much slower execution mode, and debug Compose adds more overhead on top. **Never judge performance on a debug build.**
- 🔎 Since Android 12, ART is updated through Google Play system updates (Mainline). The same OS version can run different ART/GC versions on two devices.
- 🔎 Play cloud profiles take days to collect after each release, so users on day one run mostly unoptimized code. Baseline Profiles exist to fix this.

**M1.4 Android Studio Profiler**
- Tasks: *Find CPU hotspots* (callstack sampling) vs *Java/Kotlin method tracing* vs *System trace*; "Profile with low overhead" (profileable) vs "complete data" (debuggable).
- 🔎 Instrumented method tracing adds a fixed cost to every call, so it inflates small hot methods and can point you at the wrong culprit. Use sampling to find *where* time goes; use instrumentation only to *count calls*.

**M1.5 Recording with Perfetto**
- Architecture: `traced`, `traced_probes`, data sources (ftrace, `atrace` categories, `android.surfaceflinger.frametimeline`, `linux.process_stats`, `android.log`).
- Recording three ways: ui.perfetto.dev, `record_android_trace` with a config textproto, and the on-device **System Tracing** Quick Settings tile (useful for capturing a bug on a QA tester's phone). Ring buffer vs long-trace mode.

---

## Week 2 — Reading traces like a senior

**M2.1 Thread states and scheduling**
- Running, Runnable, **Runnable (Preempted)**, Sleeping, **Uninterruptible Sleep (D)**, plus `blocked_function`.
- 🔎 A main thread sitting in *Runnable* is waiting for a CPU, not running your code. Check which core it ran on (little vs big) and the CPU frequency track before optimizing anything.
- 🔎 *Uninterruptible Sleep* with a `blocked_function` such as `filemap_fault` means a page fault: reading mmapped dex/odex/resources from disk. Typical on a cold first launch, and invisible in Studio's CPU profiler.

**M2.2 Binder, locks and frames**
- Binder: follow the flow arrow from your `binder transaction` into `system_server` to see who was actually slow.
- 🔎 ART emits slices like `Lock contention on a monitor lock (owner tid: …)`. They name the thread holding the lock you're waiting on.
- FrameTimeline (Android 12+): Expected vs Actual timelines; jank types *App Deadline Missed*, *Buffer Stuffing*, *SurfaceFlinger CPU Deadline Missed*, *Prediction Error*.
- 🔎 *Buffer Stuffing* means your frames were individually fine but the buffer queue was already backed up. Optimizing `doFrame` will not fix it.

**M2.3 Perfetto SQL and Trace Processor**
- Tables: `slice`, `thread_track`, `thread_state`, `sched`, `counter`; standard library modules (`android.startup.startups`, `android.frames.*`, `android.binder`).
- Python `trace_processor`: batch-analyse many traces and compute p50/p90, the way large companies run regression pipelines.
- Deliverable: a personal `notes/queries.sql` with your most-used queries.

**M2.4 Custom instrumentation**
- `androidx.tracing`: `trace("name") { }`, async sections with unique cookies, counters (`Trace.setCounter`); Compose composition tracing (`runtime-tracing`).
- 🔎 Sync trace sections must begin and end on the same thread. Use async sections across coroutine suspension points, because a coroutine can resume on another thread and corrupt the slice stack.
- 🔎 Section names have a length limit (127 chars). Don't build names from unbounded strings such as URLs.

---

## Week 3 — Benchmarks, profiles and memory essentials

**M3.1 Macrobenchmark**
- `StartupTimingMetric`, `FrameTimingMetric` (`frameDurationCpuMs`, `frameOverrunMs`), `TraceSectionMetric`; `CompilationMode.None / Partial(BaselineProfile) / Full`; `StartupMode.COLD / WARM / HOT`.
- Every iteration saves a Perfetto trace, so you open the p90 run rather than the average one.
- 🔎 Benchmarks on a phone that is hot or charging vary a lot (thermal throttling). Look at variance before trusting a median.

**M3.2 Baseline and Startup Profiles**
- Generating them with the `baselineprofile` module, what's inside the `.txt` rules, and dex layout optimization from Startup Profiles.
- 🔎 Sideloaded/internal builds only get your profile applied if `androidx.profileinstaller` is present. Otherwise you may be benchmarking without the profile you think you shipped.

**M3.3 Memory essentials**
- Heap dump in Studio, allocation tracking, GC in traces (`HeapTaskDaemon`), allocation churn in `onDraw` and per-frame code. Enough to recognize when GC is the cause of jank.

---

## Week 4 — Jetpack Compose performance

**M4.1 The three phases:** composition → layout → draw
- Defer state reads: `Modifier.offset { }`, `graphicsLayer { }`, `drawBehind { }` vs value-based modifiers.
- 🔎 `Modifier.background(animatedColor)` recomposes on every frame of the animation. `drawBehind { drawRect(animatedColor) }` only redraws.
- 🔎 Backwards writes (writing state that was already read in the same composition) cause an endless recompose loop that looks like a mysteriously busy CPU.

**M4.2 Stability and skipping**
- Compose compiler reports and metrics, `@Stable`/`@Immutable`, the stability configuration file, strong skipping (on by default since Kotlin 2.0.20).
- 🔎 Under strong skipping, unstable parameters are compared by **instance** (`===`). A `List` mapped again in a ViewModel on each emission still defeats skipping, even when its contents are equal.

**M4.3 Finding recompositions**
- Layout Inspector recomposition counts and skips; composition tracing in Perfetto; `derivedStateOf` vs `remember(key)`; `Modifier.Node` vs `composed { }`.

---

## Week 5 — Lists and the View system

**M5.1 Lazy lists (Compose)**
- `key`, `contentType`, item reuse, prefetch and nested prefetch, and why the *first* scroll is the worst.
- 🔎 Without stable `key`s, `remember`ed item state follows the *position*, not the item.
- 🔎 Compose is unbundled (it ships inside your APK), so without a Baseline Profile its code starts out interpreted/JIT. This is the main reason first-scroll jank in a fresh install is worse in Compose than in Views.

**M5.2 RecyclerView**
- DiffUtil off the main thread (`ListAdapter`), payloads for partial binds, `setHasFixedSize`, `GapWorker` prefetch, `ComposeView` inside rows (`ViewCompositionStrategy`).
- 🔎 For nested horizontal RecyclerViews, call `setInitialPrefetchItemCount` on the inner `LinearLayoutManager` and share a `RecycledViewPool`. Without both, every new row inflates fresh views during the scroll.

**M5.3 Layout, inflation and drawing in Views**
- Double taxation (`RelativeLayout`, weighted `LinearLayout`), `requestLayout` storms, inflation cost, overdraw, `dumpsys gfxinfo <pkg> framestats`.
- 🔎 Calling `setText` on a `wrap_content` `TextView` triggers `requestLayout`, which can re-measure the whole row (or more) on every bind or tick.
- 🔎 `requestLayout()` during a layout pass is deferred and logged as "improperly called". If layout runs on *every* frame, look for this.

**M5.4 Prove it**
- A `FrameTimingMetric` scroll benchmark for both list Labs, with and without a Baseline Profile. Write-up in `notes/`.

---

## Week 6 — ANRs

**M6.1 How ANRs work**
- Input dispatch (5 s), broadcast receivers, services, `startForeground` deadlines, content provider publish, JobScheduler. Play's **user-perceived ANR rate** vs overall ANR rate.
- 🔎 An input-dispatch ANR needs a *pending input event*. A main thread frozen for 30 s with nobody touching the screen may never ANR, which is why some freezes never appear in Vitals.

**M6.2 Why the ANR stack trace misleads you**
- 🔎 The stack trace is captured *when the timeout fires*. It often shows an innocent, fast message that happened to be running; the slow message ran earlier. This is why large companies record main-thread message history (via `Looper` message logging), as in Tencent's Matrix and BlockCanary.
- `ApplicationExitInfo` (API 30+): get `REASON_ANR` and the ANR trace from the *previous* process on next launch.

**M6.3 Classic causes, reproduced in the lab**
- Binder calls on main, disk I/O, `runBlocking` on main, lock contention with a background thread.
- 🔎 `SharedPreferences.apply()` is not fully async. Pending writes are flushed by `QueuedWork.waitToFinish()` during Activity/Service lifecycle callbacks (for example `onStop`), on the main thread.
- 🔎 **Sync barrier leak**: if a posted sync barrier is never removed, the main `MessageQueue` stops processing synchronous messages. The app freezes with an idle-looking main thread stack.
- 🔎 Class verification (`VerifyClass` slices). R8 outlines calls to newer APIs so classes don't fail verification on older devices, because a class that fails soft verification is re-verified at runtime on every launch.

**M6.4 Detection in production**
- StrictMode, watchdog-style detectors and their false positives, Play Console ANR clusters, **ProfilingManager** (API 35+) for in-field traces, and trigger-based profiling (for example on ANR) in newer releases.

---

## Week 7 — App startup

**M7.1 Measuring startup**
- Cold/warm/hot; TTID vs TTFD; `reportFullyDrawn()` / `ReportDrawnWhen`; the `Displayed` logcat line; `am start -W`; Perfetto's `android.startup` module; `bindApplication`, `activityStart`, first `Choreographer#doFrame`.
- 🔎 **`ApplicationStartInfo`** (API 35) gives real startup timestamps and start reasons from production devices.

**M7.2 Fixing startup**
- 🔎 `ContentProvider`s are created *before* `Application.onCreate()`. Libraries that auto-initialize this way add startup cost that never shows in your `onCreate`. App Startup's `InitializationProvider` lets you audit and lazy-load them.
- Splash Screen API, lazy DI graphs, moving work off the critical path, Startup Profiles. Prove it with `StartupTimingMetric`.

---

## Week 8 — Page load: network + render, and capstone

**M8.1 Network latency, broken down**
- DNS → TCP → TLS → request → TTFB → download → parse; OkHttp `EventListener` gives timing per phase.
- 🔎 Each `OkHttpClient` has its own connection pool and dispatcher threads. Several clients in one app means repeated TLS handshakes. Share them with `client.newBuilder()`.
- 🔎 The *first* request pays for TLS provider initialization and a cold connection. Pre-warming a connection during the splash screen can cut hundreds of milliseconds on slow networks.
- Reflection costs on first use (Retrofit `create`, reflection-based JSON adapters) vs codegen; HTTP/2 multiplexing; caching (stale-while-revalidate).

**M8.2 End-to-end page load metric**
- Define tap → data → first meaningful render → fully drawn using async trace sections; compare with how Airbnb (Page Performance Score) and Square (open-source *papa*) model it.
- Prefetching, parallelizing, skeletons vs layout shift, image priority, response size.

**M8.3 Capstone (light)**
- One macrobenchmark running in CI, a perf budget for the page-load metric, and a short "perf RFC" for PerfLab written as you'd present it at a staff-level review.

---

## Progress

| Week | Modules | Status | Notes |
|---|---|---|---|
| 1 | M1.1–M1.5 Foundations + first traces | ⬜ | |
| 2 | M2.1–M2.4 Reading traces | ⬜ | |
| 3 | M3.1–M3.3 Benchmarks, profiles, memory | ⬜ | |
| 4 | M4.1–M4.3 Compose | ⬜ | |
| 5 | M5.1–M5.4 Lists + Views | ⬜ | |
| 6 | M6.1–M6.4 ANRs | ⬜ | |
| 7 | M7.1–M7.2 Startup | ⬜ | |
| 8 | M8.1–M8.3 Page load + capstone | ⬜ | |
