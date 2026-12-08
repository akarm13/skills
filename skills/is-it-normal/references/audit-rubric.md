# Audit Rubric Reference

Standalone reference for `is-it-normal` when sibling skills are not installed.

## Scope resolution commands

```bash
# 1. Check uncommitted changes
git status --short

# 2. Check branch commits ahead of default branch
git diff --name-only "$(git merge-base origin/main HEAD)"...HEAD
```

## Severity ladder

- **Blocker:** broken layout/clipping, unreachable action, failing contrast on readable text/inputs, raw leakage of internal/sensitive details, or broken RTL mirroring.
- **Fix now:** clear AI UI slop (eyebrows, static pulsing badges, emojis, card inception), undefined or borrowed tokens, overflow traps (`100vw`, `1fr` without `minmax(0, 1fr)`), missing `overscroll-behavior: contain`, hype copy, or AI writing tells.
- **Flag:** deliberate brand/visual tradeoffs, missing domain/legal copy, or product behavior changes requiring human confirmation.

Group repeated instances of the same defect class into one finding with all affected paths rather than listing 15 separate bullets.

## Standalone catch-and-fix table

| Area | Catch | Fix |
| :--- | :--- | :--- |
| Chrome | Monospace eyebrow (`01 // STATUS`) above a normal heading | Delete the eyebrow; keep the plain heading. |
| Telemetry | Static `ACTIVE`, `VERIFIED`, `LIVE`, or pulsing dot on default state | Remove unless it tracks a real exception or in-flight job. |
| Leakage | Copy naming frameworks, DB columns, or internal queue states | Rewrite around what the person using the UI needs to do. |
| Overflow | `grid-template-columns: ... 1fr`, `width: 100vw`, `height: 100vh` | `minmax(0, 1fr)`, `min-w-0`, `width: 100%`, `100dvh`. |
| RTL | Physical `ml-*`, `mr-*`, `left-*`, `text-left` in localized UI | Logical `ms-*`, `me-*`, `start-*`, `text-start`. |
| Surfaces | Same radius on nested padded box; missing forced-colors edge | `outerRadius = inner + padding` (`<= 24px`); add `border: 1px solid transparent` under shadow rings. |
| Overlays | Scrollable modal/drawer scrolling the background page | Add `overscroll-behavior: contain` (`overscroll-contain`). |
| Icons | Emojis in headings/buttons or hardcoded `fill="#..."` in SVGs | Remove emojis; use one `currentColor` icon library. |
| Type | Shifting numbers, fixed `px` line-height, light weight `< 18px` | `tabular-nums`, unitless `line-height` (`1.2–1.6`), weight `>= 400`. |
| Tokens | Raw hex in components or border token used for text color | Reference semantic role tokens (`--color-text-*`, `--color-bg-*`). |
| Copy | `OK!`, `Click here`, `Oops!`, `Don't send...`, `elevate`/`delve`/em dashes | Verb-first button, destination link, actionable inline error, ON-state toggle, plain direct English. |
