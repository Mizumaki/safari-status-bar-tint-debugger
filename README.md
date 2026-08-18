# Safari Status Bar Color Debugger

https://mizumaki.github.io/safari-status-bar-tint-debugger/

A single-file, dependency-free HTML page for testing how Safari tints its own UI — the status bar area and toolbars — based on page content. Inspired by [andesco/safari-color-tinting](https://github.com/andesco/safari-color-tinting).

Safari tints its UI from colors it samples out of the page — historically also from the `theme-color` meta tag (iOS 15+) — including fixed-position elements near the viewport edges. Every factor involved in that decision is exposed here as a URL parameter with a live editor on top.

## Findings — verified on iOS 26.5 Safari

The following was confirmed with this tool on Safari in iOS 26.5:

- **`theme-color` is no longer supported.** The redesigned (Liquid Glass) Safari ignores the meta tag entirely — setting it has no effect on Safari's UI color.
- To change Safari's UI color, you must either set the **body background** or place **fixed elements** at the viewport edges.
- A **body background** tints both the top (status bar) and the bottom (toolbar) at once — the two cannot be controlled separately this way.
- **Fixed elements** can tint the top and bottom edges independently, but the element must be actually visible in the UI — if it is hidden by any technique, Safari does not sample it.

## What you can test

### Color sources and their priority

Each potential tint source can be toggled on/off independently, so you can isolate any one of them or combine them to see which wins:

- `theme-color` meta tag (added/removed dynamically, or present from first paint)
- `<body>` background
- `<main>` (content column) background
- a fixed element pinned to the top edge (status bar side)
- a fixed element pinned to the bottom edge (toolbar side)

All toggles start **off**: the bare URL renders a plain white page with no meta tag, no backgrounds, and no fixed elements.

### Fixed-element geometry

Per bar, independently for top and bottom:

- **offset** — CSS `top` / `bottom`, negative values supported, so the bar can be placed partially or fully outside the viewport
- **width** — full-width vs. narrower bars
- **height** — down to a few pixels (default: 6px)
- **opacity** — 0 to 1 via slider

### Hiding techniques, compared 1:1

Each bar has a switch per technique, so visually similar "removals" that differ at the rendering-pipeline level can be compared directly:

| Switch | Pipeline stage being tested |
|---|---|
| `display: none` | no box generated at all |
| `visibility: hidden` | box in layout, not painted |
| `opacity` (slider) | painted, but transparent |
| `pointer-events: none` | hit-testing only — painting untouched |
| negative own-height `margin` | moved out at **layout** time |
| `transform: translateY(±100%)` | moved out at **composite** time |
| `transform: scaleY(0)` | zero area at **composite** time |
| `clip-path: inset(100%)` | box in place, **painted area** clipped to zero |

Combined with negative offsets, this separates layout-level, paint-level, and composite-level removal — enough to pin down at which stage Safari's sampler looks at the page.

### Load-time vs. live tint updates

- Page colors (`theme-color`, backgrounds) are observed by Safari live; the editor applies them instantly so you can watch the tint follow.
- Fixed elements are sampled by Safari **at page load**. Edits still apply instantly for visual feedback, but a red *"changed — reload to check Safari's pick"* badge appears next to the Fixed Elements section whenever their state differs from what was loaded, and the Reload button re-runs Safari's first-paint decision on the current URL.

### Scroll and overscroll behavior

Tall gradient sections at the bottom of the page let you check how the tint follows content while scrolling, and what Safari shows in the overscroll (rubber-banding) area, where the body background is exposed.

### URL parameters

| Param | Meaning | Default |
|---|---|---|
| `theme` | `theme-color` meta; absent = no meta tag | off (`CC1111` when on) |
| `bodyBg` | body background; absent = not set | off (`006CFF` when on) |
| `mainBg` | main background; absent = not set | off (`FFFFFF` when on) |
| `top` / `bottom` | render the fixed element | off |
| `topBg` / `bottomBg` | bar background | `ffcc33` / `34c759` |
| `topOffset` / `bottomOffset` | CSS `top` / `bottom` (number = px, negatives allowed) | `0` |
| `topW` / `bottomW` | width | `100%` |
| `topH` / `bottomH` | height | `6` |
| `topOpacity` / `bottomOpacity` | opacity 0–1 | `1` |
| `topNone` / `bottomNone` | `1` = `display: none` | off |
| `topInvisible` / `bottomInvisible` | `1` = `visibility: hidden` | off |
| `topNoPtr` / `bottomNoPtr` | `1` = `pointer-events: none` | off |
| `topShift` / `bottomShift` | `1` = `transform: translateY(-100%/100%)` | off |
| `topClip` / `bottomClip` | `1` = `clip-path: inset(100%)` | off |
| `topMargin` / `bottomMargin` | `1` = negative own-height margin | off |
| `topScale` / `bottomScale` | `1` = `transform: scaleY(0)` | off |

Colors accept `#`-less hex (URL-safe), CSS color names, or any CSS background value. Lengths accept bare numbers (treated as px) or any CSS length such as `100%` or `env(safe-area-inset-top)`.

Example:

```
index.html?theme=CC1111&bodyBg=006CFF&top=1&topBg=ffcc33&topOffset=-3&topH=6
```
