# Craft Checks Reference

Concrete CSS and layout fixes for UI reviews and builds.

## Layout and overflow

| Smell or failure | Fix |
| :--- | :--- |
| `grid-template-columns: ... 1fr` or flex child overflowing with long text or tables | Set `minmax(0, 1fr)` on the grid track and `min-width: 0` (`min-w-0`) on the flex child. |
| `width: 100vw` causing horizontal scroll on desktop | Use `width: 100%` (`100vw` includes scrollbar width). |
| `height: 100vh` clipped behind mobile browser chrome | Use `100dvh` and keep bottom actions in stable chrome above the keyboard. |
| Fixed `height` or `width` clipping wrapped or translated labels | Replace with `min-height` / `max-width`, or `max-height` with `overflow-y: auto`. |
| Sticky header covering `#anchor` or focused element | Set `scroll-padding-block-start` to the sticky header height. |
| Physical `ml-*`, `mr-*`, `left-*`, `text-left` breaking RTL | Use logical properties: `ms-*`, `me-*`, `start-*`, `text-start`. |
| Adjacent borderless text/icon buttons crowding hit areas | Keep `>= 12px` between bordered controls and `>= 24px` between visible borderless glyphs. |

## Surfaces, shadows, and icons

| Smell or failure | Fix |
| :--- | :--- |
| Nested padded box sharing the same `border-radius` as its child | Set `outerRadius = innerRadius + padding + borderWidth` (treat as separate surfaces past `24px` padding). |
| `box-shadow: 0 0 0 1px` outline disappearing in forced-colors mode | Add `border: 1px solid transparent` alongside the shadow ring. |
| Tinted `outline-slate-*` / hex border leaving color fringe on photos | Use `outline: 1px solid oklch(0 0 0 / 0.1)` (`oklch(1 0 0 / 0.1)` in dark mode) with `outline-offset: -1px`. |
| Scrollable dialog, drawer, or menu scrolling the background page | Add `overscroll-behavior: contain` (`overscroll-contain`). |
| `:hover` sticking after tap on touch screens | Gate hover-only styles inside `@media (hover: hover)` (built into Tailwind v4 `hover:`). |
| Hardcoded `fill="#..."` / `stroke="#..."` inside UI icon SVGs | Switch to `currentColor` and vary opacity or weight by state. |

## Typography and color tokens

| Smell or failure | Fix |
| :--- | :--- |
| Shifting digits in counters, timers, prices, or table columns | Add `font-variant-numeric: tabular-nums` (`tabular-nums`). |
| Light font weights (`100–300`) below `18px` or fixed `px` line-height | Use weight `>= 400` below `18px` and unitless `line-height` (`1.2–1.3` headings, `1.5–1.6` prose). |
| Raw hex/`rgb()`/`oklch()` literals or primitive tokens (`bg-blue-600`) in components | Map primitives to semantic role tokens (`--color-accent-solid`, `--color-text-secondary`). |
| Separator token reused for body text or muted text failing `4.5:1` | Create or assign a dedicated text token and measure foreground against its actual container surface. |
| Status color within `15deg` OKLCH hue of primary accent, or dark mode identical to light | Separate hues by `>= 15deg`; lower accent chroma and widen dark surface steps for dark mode. |
