# Performance

Glass is the most expensive thing this system draws. Each `hazeSource` records its content into a graphics layer; each visible `hazeEffect` samples that layer and renders its own blurred, tinted region, on **every frame the source changes**. Scrolling changes it every frame, and at 120 Hz a frame has 8.3 ms.

## Blur budget

Treat blur as a budget each screen spends. It is spent by the number of sources (each one records content) and by the total area of effect bounds, including blur padding. Downsampling reduces blur work but not source recording or compositing.

| Spend | Rule |
| --- | --- |
| Sources | One `hazeSource` per screen: the scaffold's content slot. A second source inside the content, such as a per-list or per-page backdrop for its own band, records that content again. Soften that edge with a gradient instead. Never attach a source per lazy row. |
| Controls | One `hazeEffect` per floating control, applied to the measured capsule itself, never to a full-screen positioning container: clipping and transparent masks do not guarantee smaller intermediate buffers. The design limit is 3 effects over a scrolling list. When a screen needs more (a split header with trailing actions plus a dock is 4), group controls first (joined header, actions moved into the dock); otherwise record the extra effect as an override with a measurement. A large blurred panel or sheet always gets a measured review. |
| Edges | Scroll-edge bands are a gradient scrim, without blur. A full-width band is the largest effect area on the screen. Apple's scroll edge effect blurs and fades; on Android the fade alone carries legibility at a fraction of the cost. |
| Motion behind glass | Keep looping animation (shimmer, spinners, animated images) out of the region behind controls: anything moving in the source re-blurs every effect over it on every frame, even while the list is still. |
| Input scale | Every `hazeEffect` sets `inputScale = GlassInputScale` (`HazeInputScale.Fixed(.16f)`). |
| Content | No effect on list items, cards, chips or pager pages. Content is opaque (layer rule), and an effect inside a lazy list multiplies by the visible rows. |
| Off-screen | An effect draws only while its control is visible. A hidden control (`alpha = 0`, off-screen) leaves composition rather than drawing transparent; a contracted control that is still visible keeps its glass. Prefer one persistent control overlay above a pager; page-owned effects draw only on the settled current page. |
| Solid state | When glass is solid (inline, keyboard open, short window, shared-bounds morph, blur switched off) attach no `hazeEffect` at all. A transparent tint over a live blur still pays for the blur. |

Why these limits: Haze's [performance guide](https://chrisbanes.github.io/haze/latest/performance/) ranks the levers as reduce the affected area, remove effects, lower quality, prefer uniform blur over progressive, and keep unrelated animation out of sources. Its [benchmarks](https://chrisbanes.github.io/haze/latest/benchmark-results/) (run on Haze 2) found a few glass effects no slower than one but many clearly slower, and every full-screen source costing extra GPU memory. Downsampling alone recovers little; area, effect count and source count decide the cost. Apple's Liquid Glass guidance agrees from the design side: use glass sparingly, only on the most important functional elements, and never stack glass on glass.

## Haze settings

Haze 1.6 defaults favour quality. Set these once in the shared primitives, never per screen. Haze 2 replaces `inputScale` with `HazePerformanceMode`: use its `Default` (`Balanced`), and try `Performance` before anything else.

- **`inputScale`** defaults to `HazeInputScale.None` (full resolution). `Auto` gives full resolution below a 7 dp radius, 1/2 when a `mask` or `progressive` is set, and 1/3 otherwise, so masked effects save least. `Fixed(.16f)` samples about 2.6 % of the pixels. It is the system's chosen default, subject to visual review: check dense text and high-contrast images on a low-density screen when adopting it.
- **One blur switch.** Create the scaffold state with `rememberHazeState(blurEnabled = Build.VERSION.SDK_INT >= 31 && allowBlur)`, where `allowBlur` follows an app-level reduced-transparency or performance setting (and optionally power saver). Never set `blurEnabled` on individual effects: that overrides the state, and forcing it on below API 31 switches Haze to its far slower RenderScript path. When blur is off, the scaffold attaches no source and the primitives render their solid state with no effect: one source when blur is on, zero when off.
- **Static style.** Haze caches its blur effect by parameters. Keep `blurRadius`, tint and noise constant so the cache is reused. Read animated values (effect `alpha`, `mask`) inside the `hazeEffect { }` block, which invalidates drawing without recomposing.
- **No progressive blur.** `HazeProgressive` uses different implementations on API 31–32 and 33+, adds per-frame shader work, and can crash software-rendered GPUs such as CI emulators. When a soft blur edge is a recorded override, use a `mask`.
- **Advanced options.** Leave `canDrawArea`, `clipToAreasBounds` and `drawContentBehind` at their defaults unless correcting a demonstrated rendering issue; none is a general performance switch. If a recorded override needs a second source, give it a stable key and explicit z-order and restrict effects to it with `canDrawArea`.

## Windows and transitions

- **Sheets and dialogs** are separate windows and cannot see the screen's source. A glass sheet is an in-window overlay drawn as a sibling of the content, or it uses the solid fill.
- **Shared-bounds morphs** draw both ends solid until the morph settles: the transition overlay has no source. A morph spring runs longer than a fade, so it draws more frames at unchanged per-frame cost.
- **Panel entrances** use scale or slide. Fading a glass panel through partial alpha shows the sharp content through the blur as doubled text.

## Frame work outside the blur

Main-thread costs that show up alongside blur cost:

- **Scroll state in layout or draw.** Collapse progress, band visibility and dock contraction go through `Modifier.offset { }`, `graphicsLayer { }`, `drawWithCache` or a `derivedStateOf` that changes only at thresholds. Reading a scroll offset in composition recomposes the screen every scrolled frame. Cache brushes and styles instead of rebuilding them per frame.
- **Background work stays still.** A periodic refresh must not animate layout (for example opening a gap above the list): that recomposes the page on every frame of the animation. Show progress in a floating control.
- **Filter once per keystroke.** Derive the filtered list and per-row flags (selected, matched) in one pass outside the rows. Scanning the whole selection from every row multiplies each keystroke's cost by the visible rows.

## Build

- Release builds run R8 (`isMinifyEnabled = true`). Without it, Compose and every library run unoptimized bytecode.
- Ship `androidx.profileinstaller` and a baseline profile. ProfileInstaller only queues the profile; until the device compiles it, a sideloaded update may run less optimized code and feel slower.

## Measuring

An emulator cannot tell you how slow glass is on a phone: its host GPU absorbs blur work that would miss deadlines on a device. It can tell you three things, in order of trust: whether the screen is within the blur budget (deterministic), whether main-thread work regressed (reliable), and whether render cost moved between builds on the same emulator (a proxy that can come out inconclusive). Run all three for every change that adds, enlarges or moves a glass effect, and for every report of lag. A physical device, when one is available, confirms the result; its absence never skips the steps.

### 1. Budget audit (deterministic)

- **Code**: exactly one `hazeSource` per screen; `hazeEffect` appears only in the shared primitives; every effect sets `GlassInputScale`; no `HazeProgressive`; no effect inside a lazy item.
- **Glass effect test**: the glass primitives mark their effect node with a semantics property, so an instrumented test can find every live effect:

  ```kotlin
  val GlassEffectKey = SemanticsPropertyKey<Unit>("GlassEffect")
  // GlassSurface adds .semantics { this[GlassEffectKey] = Unit } next to hazeEffect (see RECIPES.md)
  composeRule.onAllNodes(SemanticsMatcher.keyIsDefined(GlassEffectKey), useUnmergedTree = true)
  ```

  For each screen, at the top and scrolled, the test first asserts that the controls it expects are marked (so it cannot pass by finding nothing) and that none are marked with blur switched off. Then it asserts the count is within the budget, that no effect spans the window's width unless it is a recorded override the test lists by tag, that each effect's layout bounds match its control (an oversized container), and that controls the screen state hides carry no mark. It records the summed effect layout area per screen as a proxy to compare against the previous build. Semantics sees layout bounds only, not Haze's buffers or whether a shader ran; the test proves structure, not cost. None of it depends on the machine's speed.

### 2. Main-thread work

Main-thread cost reproduces on an emulator. During one scripted scroll, the screen root and the controls should recompose only when something crosses a threshold (collapse, dock contraction); investigate any sustained per-frame recomposition of the root, the controls, or visible rows whose data did not change. Check it with Layout Inspector's recomposition counts or a debug-only counter, and compare the `Slow UI thread` count and `framestats` `IntendedVsync` to `SyncQueued` (UI-thread work plus scheduling delay) between builds.

### 3. Render cost on a pinned emulator (relative)

Compare builds, never absolute numbers, and only on one pinned setup. Guest frame timings are an end-to-end proxy: they do not measure the host's shader execution directly. If the app has a Macrobenchmark module, prefer it to `dumpsys`: a scrolling `FrameTimingMetric` run reports P90 `frameDurationCpuMs` and, on API 31+, `frameOverrunMs` (set `androidx.benchmark.suppressErrors=EMULATOR`). Otherwise:

1. **Emulator**: one dedicated AVD on API 31+ (blur needs it), cold-booted (`-no-snapshot-load`), nothing else building or running, the device mirror stream stopped. Pin the emulator version, system image, resolution, density and refresh rate. Prefer software rendering (`-gpu swiftshader`; `swiftshader_indirect` is deprecated since emulator 36.4.9) so GPU work runs on the guest-visible CPU path, and confirm the active renderer with `adb shell dumpsys SurfaceFlinger | grep GLES`. If that AVD is unstable, use host GPU and treat step 3 as weak evidence.
2. **Build** a minified, profileable variant (for example a `preview` build type: release config, debug signing, `profileable`, its own application ID). After each install run `adb shell cmd package compile -m speed -f <package>` so every build runs the same fully compiled code, independent of profile installation.
3. **Capture**: `adb shell dumpsys gfxinfo <package> reset`, one scripted gesture from the same restored scroll position (for example a 650 ms `input swipe`), wait one second, `dumpsys gfxinfo <package> framestats`. Parse the `framestats` CSV by its header, keep rows with `Flags` 0, and convert nanoseconds to milliseconds. Per capture, record missed deadlines / rendered frames, p95 frame time, the `Slow issue draw commands` count, and the median `IssueDrawCommandsStart` to `FrameCompleted` interval (render work plus GPU wait and sync: the render-side proxy).
4. **Compare**: one excluded warm-up gesture per fresh process, the same data on screen, at least 6 gestures per build as a starting sample. Run three builds: before (A), after (B), and after with blur switched off (C), interleaved A/B/C then C/B/A. Compare medians; the spread is the min–max range of one build's repeated runs. A change regresses when its median render proxy lies outside the previous build's spread; the blur-off build shows how much of the render cost is glass. If blur-on and blur-off cannot be told apart beyond the spread, report render cost as inconclusive and rely on steps 1 and 2. A rise that persists is a finding to fix or record as an override, even when the emulator still hits its deadlines.
5. **Record** the emulator version, AVD and its flags, renderer, builds, the three-way table and the audit result in the app's `docs/performance/` with the date, and link it from the design doc where any override is described.

When a physical device is available, repeat step 3 on it at its native refresh rate with mirroring stopped, and judge it the same way: against the previous build and the blur-off build, not a fixed threshold.
