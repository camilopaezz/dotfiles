---
name: android-glass-ui
description: Visual system for Jetpack Compose apps that combine Material 3 Expressive with a Liquid Glass control layer. Use when building, restyling, or reviewing any Android screen, component, header, dock, sheet, list, or motion in an app that follows this system.
---

# Android glass UI

One system, two **layers**:

- **Content layer** — cards, lists, images, text. Opaque Material 3 Expressive surfaces from the color scheme. Scrolls edge to edge, under the system bars and under the controls.
- **Control layer** — headers, docks, tab bars, search fields, action panels, snackbars, mini players. Floating **glass** capsules that blur the content layer beneath them.

Every element belongs to exactly one layer. Glass is the signal "this floats and controls"; content never wears it, and controls never sit on an opaque bar. Most inconsistency between runs comes from blurring that line or inventing a new value, so the work is classification and reuse, not invention.

## Steps

1. **Load the app's design doc** (usually `docs/android-design.md`). It records behaviour and the app's **overrides** of this system; an override beats this skill. Done when you can name the app's existing glass primitives (the shared surface, edge band, scaffold) and their file paths. If the app has none yet, port the primitives from [RECIPES.md](RECIPES.md) into a shared `ui/common` file before touching any screen.
2. **Check the theme.** Compare the app's theme files (typography, shapes, color scheme) with [TOKENS.md](TOKENS.md). The theme is shared by every screen, so fix mismatches there only when the task covers the theme or the whole app. For a narrower task, keep using the theme's roles (never patch around a mismatch inside the screen), list each mismatch in your report, and ask before changing app-wide values. Done when every type role's tracking and weight, every shape, and every fallback color role either matches the tokens or a recorded override, or is listed as a mismatch.
3. **Classify** every element you will touch as content or control layer. Done when each one has a layer and a recipe name from [RECIPES.md](RECIPES.md).
4. **Build from primitives.** Wrap controls in the app's shared glass surface; style content with color-scheme roles and theme shapes. Take every number from [TOKENS.md](TOKENS.md). When a design truly needs a value the tokens lack, add it once as a named constant and record it as an override in the app's design doc — the next run reads it there. Done when the diff contains no inline blur, tint alpha, input scale, rim, hex color, corner radius, or animation spec outside the theme and the shared primitives, and the screen stays within the **blur budget** in [PERFORMANCE.md](PERFORMANCE.md).
5. **Verify on an emulator or device** with [REVIEW.md](REVIEW.md). Done when every checklist item passes with a screenshot you have looked at, light and dark, at the top and scrolled. When the change adds, enlarges or moves a glass effect, or answers a report of lag, also run the budget audit and the emulator comparison in [PERFORMANCE.md → Measuring](PERFORMANCE.md#measuring) and record the result.
6. **Update the app's design doc** for any behaviour or override you added, in the doc's existing style.

## Rules that hold everywhere

- Blur only what sits behind a control: the content layer is the screen's single blur source; controls and edge bands are its siblings, so nothing blurs itself.
- Blur is a **budget**: one source per screen, one effect per control at `GlassInputScale`, gradient-only edge bands, static blur style. Every extra or full-width effect is paid on every scrolled frame ([PERFORMANCE.md](PERFORMANCE.md)).
- One glass surface per control. Inside a capsule, distinguish children with a tonal fill (selected item: `secondaryContainer`), never a second glass.
- Glass carries no elevation shadow; its edge is the lit rim.
- Every color is a `MaterialTheme.colorScheme` role, so dynamic color, light, and dark work without branches. Brand or data colors (route, album) enter only through their recipe.
- Motion comes from `MaterialTheme.motionScheme`: spatial specs for size and position, effects specs for alpha and color.
- Controls shrink to clear content while scrolling down and restore on scroll up, at either end of the list, and with touch exploration or animations disabled.
- Accessibility is part of the look: 48 dp targets, containers that grow with font scale, full labels where text ellipsizes.
- A floating control drops into the content flow, with a solid tonal fill, when the window is too short or the keyboard covers it; never blur in that state.
