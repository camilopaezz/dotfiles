# Recipes

Each recipe names its layer. Blur uses `dev.chrisbanes.haze`. Take blur settings from this file and [PERFORMANCE.md](PERFORMANCE.md), even when an app's existing code differs: older code may predate the blur budget.

## Primitives

Port these once per app into `ui/common`; every screen builds on them.

### Glass scaffold

The content slot is the screen's only `hazeSource`, attached only while blur is enabled; never add a second one inside the content. Controls and edge bands are drawn as siblings above it, so nothing feeds back into its own blur. System status icons sit over a clear inset; content scrolls behind the header with list `contentPadding`, never behind an opaque strip. The scaffold creates the backdrop with `rememberHazeState(blurEnabled = Build.VERSION.SDK_INT >= 31 && allowBlur)`, the screen's one blur switch.

```kotlin
CompositionLocalProvider(LocalBackdrop provides backdrop, LocalFloatingInsets provides insets) {
    Scaffold(topBar = topBar, bottomBar = bottomBar, snackbarHost = snackbarHost, contentWindowInsets = insets) { padding ->
        Box(Modifier.fillMaxSize().windowInsetsPadding(insets.only(WindowInsetsSides.Top + WindowInsetsSides.Horizontal))) {
            Box(Modifier.fillMaxSize().then(if (backdrop.blurEnabled) Modifier.hazeSource(backdrop) else Modifier)) {
                content(paddingWithoutStatusInset)
            }
            ScrollEdgeBand(top = true, visible = canScrollBack, height = headerHeight + 20.dp, Modifier.align(Alignment.TopCenter))
            ScrollEdgeBand(top = false, visible = canScrollForward, height = dockHeight + 20.dp, Modifier.align(Alignment.BottomCenter))
        }
    }
}
```

### Glass surface

```kotlin
@Composable
fun GlassSurface(modifier: Modifier = Modifier, shape: Shape = CircleShape, blurred: Boolean = true, content: @Composable () -> Unit) {
    val c = MaterialTheme.colorScheme
    val source = if (blurred) LocalBackdrop.current?.takeIf { it.blurEnabled } else null // the scaffold's one blur switch
    val rim = Brush.verticalGradient(listOf(
        lerp(c.surfaceContainerHigh, Color.White, .55f).copy(alpha = if (c.surface.luminance() < .5f) .55f else .85f),
        Color.Transparent,
        c.outlineVariant.copy(alpha = .25f),
    ))
    val effect = if (source != null) Modifier.clip(shape).hazeEffect(source, HazeStyle(
        backgroundColor = c.surface,
        tint = HazeTint(c.surfaceContainerHigh.copy(alpha = .60f)),
        blurRadius = 20.dp, noiseFactor = 0f,
    )) { inputScale = GlassInputScale } // HazeInputScale.Fixed(.16f); Haze's default blurs at full resolution
        .semantics { this[GlassEffectKey] = Unit } // marks live effects for the glass effect test (PERFORMANCE.md)
    else Modifier
    Surface(modifier.then(effect), shape = shape,
        color = if (source != null) Color.Transparent else c.surfaceContainerHigh,
        contentColor = c.onSurface, border = BorderStroke(1.dp, rim), content = content)
}
```

`blurred = false` is the solid state: inline placement, short windows, keyboard open, and during a shared-bounds morph (the transition overlay has no blur source). With blur switched off on the scaffold, every surface takes the same solid state.

### Scroll-edge band

A `surface` gradient scrim with no blur, softening content as it passes under the floating controls; the top band starts at the lower edge of the clear status inset. A full-width blur here is the largest effect area on the screen (see [PERFORMANCE.md](PERFORMANCE.md)). Bands pass touches through, fade with list scrollability, and leave composition once faded out. The gradient is cached and the fade runs in the draw layer, so neither recomposes per frame.

```kotlin
@Composable
fun ScrollEdgeBand(top: Boolean, visible: Boolean, height: Dp, modifier: Modifier = Modifier) {
    val surface = MaterialTheme.colorScheme.surface
    val fade = MaterialTheme.motionScheme.fastEffectsSpec<Float>()
    val brush = remember(surface, top) {
        val stops = arrayOf(0f to surface, .5f to surface.copy(alpha = .9f), 1f to Color.Transparent)
        Brush.verticalGradient(*if (top) stops else stops.reversedArray().map { (p, c) -> 1f - p to c }.toTypedArray())
    }
    // fadeIn/fadeOut animate in graphicsLayer and remove the node after exit
    AnimatedVisibility(visible, modifier, enter = fadeIn(fade), exit = fadeOut(fade)) {
        Box(Modifier.fillMaxWidth().height(height).background(brush))
    }
}
```

A blurred band is an override: record it in the app's design doc with a measurement showing the screen stays within budget. It then uses a `mask` (never `HazeProgressive`), `GlassInputScale`, and the content slot's backdrop, never a second source.

### Data color chip

Content layer, glass finish without blur: the tint is composited against the real card or screen color to pick the label color. Shape and padding stay with the chip, never per screen. See TOKENS → Color roles.

## Control layer

### Floating header

Back control and title as glass capsules over the scroll content, 52 dp high, `titleMedium` label that wraps and grows the capsule. Two accepted shapes; the app's design doc picks one and every screen uses it:

- **Split**: 52 dp back circle + separate title capsule, 10 dp apart.
- **Joined**: one capsule holding back icon and title.

Trailing actions group into one capsule of 48 dp icon targets.

### Collapsing large title

The expanded title is content (`displaySmall`, left aligned at the gutter, scrolls with the list). As it scrolls under the header, fade it out (gone by ~45 % collapse) and crossfade the header capsule's label to the screen title after 60 %. Tapping the collapsed label opens whatever the large title opened. Returning to the top restores it before pull-to-refresh can arm.

### Bottom dock

Centered glass pill holding the screen's primary actions. The primary action uses a `primaryContainer` inner pill with icon + label; secondary actions are 48 dp icon targets. Scrolling down past the 10 dp threshold contracts the primary to its icon; scrolling up, reaching either end, or changing page expands it. Animate width with the spatial spec and the label with the effects spec. Keep the label with touch exploration or animations disabled.

### Tab bar

Same glass pill. The selected tab is a `secondaryContainer` inner pill with icon + label; others are icon-only. When a companion control exists (mini player, active trip), stack it as its own glass capsule 8–12 dp above the bar; on scroll down the companion collapses into a circle beside the contracted bar and expands back on scroll up.

### Action panel

Detached glass panel at the bottom with the screen's commit actions (save, delete). The list extends behind it with scrollable bottom padding so the last row clears it. With the keyboard open or a window shorter than 480 dp, the panel joins the end of the list with a solid tonal fill.

### Search field

A glass capsule beside the back control. Opening search from a header icon capsule morphs that capsule into the field (shared bounds, spatial spec): icons fade out first, the field fades in as the shape settles.

### Snackbar and sheets

Snackbars are glass, `extraLarge` corners, sitting 12 dp above the dock and accounting for the keyboard separately. Bottom sheets are frosted, with a drag handle and `extraLarge` top corners. A Material `ModalBottomSheet` is its own window and cannot see the screen's backdrop, so a glass sheet is an in-window overlay drawn as a sibling of the content; otherwise the sheet uses the solid fill.

## Content layer

### Content card

`surfaceContainerHigh`, `extraLarge` corners, 16 dp padding, 12 dp between cards. Lead with the data chip, then the title (`titleMedium`), then the hero value (`headlineLarge`), then metadata in `onSurfaceVariant`.

### Segmented group (settings, menus, profile)

The standard for any list of settings or navigation rows.

- Each row is its own `surfaceContainer` segment, 2 dp from its neighbours; the first row has 28 dp top corners, the last 28 dp bottom corners, the rest 4 dp.
- Row: 24 dp leading icon in `onSurfaceVariant`, title `bodyLarge`, optional supporting line `bodyMedium` in `onSurfaceVariant`, trailing chevron / switch / radio. Min height 56 dp single-line, 72 dp with supporting text, growing with font scale.
- Each row is one accessible control (`toggleable`, `selectable`, or `clickable` on the whole row).
- Section label above the group: `titleSmall`, `onSurfaceVariant`, inset 16 dp from the group edge, 24 dp above / 8 dp below.
- Choices (theme: system / light / dark) are rows with radios in one group, not a card with a divider.

### Prose and notices

Long explanations live in a quiet card (`surfaceContainerLow`, `bodyMedium`), or behind a row that opens a detail screen when longer than ~3 lines. Anything the user should notice first is a callout card (`tertiaryContainer`, icon + `titleMedium` heading, body, optional inline text action).

### Media card

Full-bleed image clipped to `medium` corners with the glass rim; title and subtitle over a bottom `surface`→transparent scrim. Horizontal shelves use 16 dp between cards and a `titleLarge` section header with a trailing chevron when it opens a full list.

### Immersive detail

When a detail screen has a dominant image or brand color, tint the screen background from it (extract with Palette, fade to `surface` toward the bottom). Primary actions there may be large naked icons without containers; the glass controls stay unchanged on top.

### Destructive action

Full-width pill: `errorContainer` fill, 1 dp `error` rim at 40 %, icon + label in `onErrorContainer`. Confirm with the item's name and offer undo.
