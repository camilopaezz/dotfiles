# Review

Verify on a device or emulator, through the host's device tools when available. Use populated data: live first, the app's mock build when live data is empty (label it as sample data).

## Captures

Screenshot each changed screen and look at every image:

1. Dark theme, top of the list.
2. Dark theme, scrolled so content passes under the header and the dock.
3. Light theme, the same two positions.
4. Font scale 2.0 (or the largest the device offers), top of the list.
5. If the change touches a floating panel or search: keyboard open.

Compare against the same screen before the change, and against a sibling screen that already follows the system (settings vs. search, details vs. home).

## Checklist

Each item passes on every capture where it applies.

- **Layer**: every control floats as glass, or shows its solid state where the recipe calls for it; every card, row, and image is opaque content. Nothing in the content layer is blurred or translucent except data chips.
- **Blur**: content passing under a control reads as soft color, not legible text; the space between separate capsules is clear.
- **Rim**: every glass capsule shows the lit top edge in both themes; no glass has a shadow.
- **Bands**: the status-bar and dock edges soften scrolled content and disappear at the list ends.
- **Tokens**: gutters, gaps, corners, and type roles match [TOKENS.md](TOKENS.md) or a recorded override; text tracking is uniform across body copy.
- **Siblings**: headers, section labels, rows, and buttons look identical to the same element on a sibling screen.
- **Color**: no hard-coded color; switching wallpaper colors or theme changes everything consistently.
- **Motion**: docks contract on scroll down and restore on scroll up and at the ends; labels crossfade rather than pop.
- **Scale**: at the largest font, containers grow, nothing clips, targets stay ≥ 48 dp, and floating controls fall back to inline where configured.
- **Clearance**: the last item scrolls above the dock or panel.
- **Budget**: one `hazeSource` per screen; every `hazeEffect` comes from a shared primitive with `GlassInputScale`; no blurred edge band or effect on content without a recorded override; with blur switched off every control renders its solid fill legibly; the glass effect test passes. When the change adds, enlarges or moves a glass effect, or answers a lag report: the emulator comparison shows no render regression beyond run-to-run spread, or is reported inconclusive ([PERFORMANCE.md](PERFORMANCE.md)).

Report which captures you took, the budget audit, the frame comparison with the emulator setup and table when it ran, and any item that fails, with the screenshot path.
