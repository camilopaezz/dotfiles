# Tokens

The fixed numbers of the system. Reference them through named constants or theme values; an app records any deviation as an override in its design doc.

## Glass (control layer)

| Token | Value |
| --- | --- |
| Blur radius | 20 dp, noise 0; static, never animated |
| Input scale (`GlassInputScale`) | `HazeInputScale.Fixed(.16f)` on every effect |
| Tint | `surfaceContainerHigh` at 60 % |
| Solid fill (inline, transition, short window, blur off or API < 31) | `surfaceContainerHigh` |
| Content color | `onSurface` |
| Rim | 1 dp vertical gradient: top `lerp(surfaceContainerHigh, White, .55)` at 85 % light / 55 % dark → transparent → `outlineVariant` at 25 % |
| Shadow | none |

## Scroll-edge band

Softens content passing under floating controls and the status bar.

| Token | Value |
| --- | --- |
| Height | measured control height (or bottom dock + safe inset + spacing) + 20 dp |
| Blur | none (a blurred band is a measured override, see [PERFORMANCE.md](PERFORMANCE.md)) |
| Scrim | `surface`: opaque at the outer edge, 90 % at 50 % of the band, transparent at the inner edge |
| Visibility | fades in with `fastEffectsSpec` once the list can scroll past its edge; removed when hidden |

## Blur budget

| Token | Value |
| --- | --- |
| Blur sources | 1 per screen (the scaffold content slot) while blur is on; 0 when off |
| Blur switch | one `blurEnabled` on the scaffold `HazeState`: API 31+ and the app's reduced-transparency/performance setting |
| Blurred controls over a scrolling list | ≤ 3 effects (design limit; group controls first, otherwise a measured override); large panels and sheets get a measured review |
| Effect bounds | each effect matches its visible control; none spans the window width except a recorded override |
| Render regression | within the spread of repeated runs of the previous build, on the same emulator or device |

## Layout

| Token | Value |
| --- | --- |
| Screen gutter | 20 dp horizontal, plus display-cutout insets |
| Floating header | 52 dp controls; 16 dp above, 4 dp below, after the status inset; 10 dp between capsules |
| Bottom dock | centered; safe bottom inset + 16 dp |
| Snackbar | 12 dp above the dock or panel; min height 52 dp; `extraLarge` corners; glass |
| Action panel | 20 dp outside, 12 dp inside, 8 dp between children; `extraLarge` corners |
| Content cards | 12 dp apart; 16 dp padding (24 dp for empty/notice cards) |
| Segmented groups | 2 dp between rows; 24 dp between groups |
| Touch target | ≥ 48 dp; header circles 52 dp |
| Short window | < 480 dp tall: floating panels drop inline with the solid fill |

## Shape

| Role | Corner |
| --- | --- |
| `extraSmall` | 12 dp |
| `small` | 16 dp |
| `medium` | 24 dp |
| `large` | 28 dp |
| `extraLarge` | 32 dp — content cards, panels, snackbars |
| Controls, chips, docks | full pill (`CircleShape`) |
| Segmented group | outer corners `large` (28 dp), inner corners 4 dp |

## Color roles

| Use | Role |
| --- | --- |
| Screen | `surface` |
| Content card | `surfaceContainerHigh` |
| Quiet card (empty state, notice) | `surfaceContainerLow` |
| Segmented row | `surfaceContainer` |
| Selected item, selected segment | `secondaryContainer` / `onSecondaryContainer` |
| Primary action in a dock | `primaryContainer` / `onPrimaryContainer` |
| Callout card (beta, warning, explanation that needs attention) | `tertiaryContainer` / `onTertiaryContainer` |
| Destructive button | `errorContainer` fill, `error` at 40 % rim, `onErrorContainer` |
| Secondary text, section labels, leading icons | `onSurfaceVariant` |
| Data color chip (route, album) | data color at 72 % over the actual backdrop; rim `lerp(color, White, .65)` at 65 % → color at 25 %; text black or white by luminance > 0.179 of the composited fill |

Dynamic color is on by default on Android 12+, with the app's fallback palette below that.

## Type

One family for the whole app, bundled. Headings Medium weight; body Regular.

| Role | Use | Adjustment |
| --- | --- | --- |
| `displaySmall` | expanded screen title | 36/42 sp, tracking −0.8 sp |
| `headlineLarge` | hero values (ETA, big numbers) | 32/38 sp, tracking −0.6 sp |
| `titleLarge` | section headers in feeds | Medium |
| `titleMedium` | every floating header label, card titles | Medium |
| `titleSmall` | settings section labels | `onSurfaceVariant` |
| `bodyLarge` / `bodyMedium` | rows, prose | tracking 0 sp |
| `label*` | chips, buttons, metadata | tracking 0 sp, Large is Medium |

Every body and label role uses 0 sp tracking, so prose and rows share one texture. Brand wordmark: its own style, 22/28 sp Medium, −0.6 sp.

## Motion

| Change | Spec |
| --- | --- |
| Size, position, morphs, shared bounds | `motionScheme.defaultSpatialSpec()` |
| Alpha, color, crossfades | `motionScheme.fastEffectsSpec()` |
| Staged choreography (content fading in after a morph settles) | fixed `tween` delays, kept in the shared transition file |
| Scroll-direction trigger | 10 dp threshold before contracting or expanding |
| Large title fade | gone by 45 % collapse |
| Header title swap | crossfade after 60 % collapse |
