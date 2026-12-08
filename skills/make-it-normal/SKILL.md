---
name: make-it-normal
description: >-
  Audits and eliminates LLM UI slop while enforcing restrained, functional
  interface craft across layout, spacing, surfaces, color tokens, typography,
  icons, and UI copy. Use when designing, building, reviewing, or polishing
  web, mobile, or admin interfaces, components, forms, or dashboards.
---

# Make It Normal

Visual flourish and layout exist only to orient the user, communicate state, and reduce cognitive friction. If a design choice only exists to announce that the creator knew how to make it, delete it.

Ask before keeping any animation, gradient, border, badge, or label: *"Does this communicate a state change or guide attention to a high-priority action?"* When the answer is no, cut it.

Watch for the three defaults behind AI-generated clutter: distributional convergence (the 2019–2024 Tailwind purple card grid), RLHF flamboyance (flashy badges and startup slogans), and context leakage (bleeding implementation details or DB field names into user-facing labels).

## Eight UI smells to cut

1. **Monospace eyebrows and tactical furniture.** Delete uppercase tracking-spaced tags stamped above headers (`01 // OVERVIEW - ACTIVE`, `// SYSTEM STATUS: OPTIMAL`). Let plain headings (`Project Settings`) carry the section. Keep monospace strictly for terminal output, code, IDs, or serial numbers.
2. **Context leakage in copy and headers.** Never surface build tools, prompt rules, database names, or internal queue states (`"100% Client-Side WebAssembly"`, `"Real services, no mocks"`, `"Your upload is in the queue"`, `[Save 3 contacts as known people]` from `relation: known`). Read every string as the person using the tool.
3. **Pulsing badges and fake telemetry.** Reserve badges for exceptional or non-default states (`DISCONNECTED`, `ERROR`, `SYNCING (3 left)`). Never put `ACTIVE`, `VERIFIED`, `LIVE`, or pulsing radar dots on perpetual states or static pages.
4. **Generic purple and aurora monoculture.** Avoid unprovoked `#6366f1`/`#8b5cf6` buttons, 135-degree diagonal gradients, and blurry background aurora blobs. Use high-contrast neutrals with one deliberate brand accent and flat solid fills where gradients add no meaning.
5. **"Fingernail" cards and card inception.** Avoid curved top-edge pill tabs and nested bordered boxes inside uniform `repeat(auto-fit, minmax(280px, 1fr))` grids. Separate content with whitespace, divider rules, and typographic scale. Give the primary workspace visual weight and keep secondary details compact.
6. **Emoji and icon over-decoration.** Ban emojis in UI controls and headings (`🚀`, `✨`, `💡`). Use one single-weight icon set only when an icon adds functional clarity.
7. **Performative marketing copy.** Ban hype verbs (*elevate, supercharge, unleash, streamline, empower, unlock, transform*), empty slogans (*"It's not just a dashboard, it's your command center"*), redundant hints next to buttons, and instruction labels on disabled buttons. Write literal nouns and verbs (`"Assign bugs, track progress, and ship updates."`).
8. **Second-order "tasteful AI" trap.** Do not swap Tailwind purple for warm oatmeal (`#FBF9F5`) + high-contrast editorial serif + JetBrains Mono + terracotta/sage + `//` headings regardless of domain. Match the visual system to the actual medium and problem.

## Craft defaults

Keep the project's existing tokens, component library, and density system when they are consistent. Apply these defaults wherever a design needs structure or repair:

### Layout and spacing

- Group with space first, background shapes second, and separator lines last. Leave at least 2x as much space between groups as inside one.
- Align elements to a few shared edges and give each view one primary action (put 4+ secondary actions behind a menu).
- Keep DOM order matching visual order (avoid `order` or `row-reverse` tricks) and put identifying content at the leading edge, metadata and actions at the trailing edge.
- Use logical CSS properties (`margin-inline-start`, `padding-inline-end`, `text-align: start`) so RTL mirroring works without per-direction overrides.
- Prevent clipping and overflow: use `minmax(0, 1fr)` on grid tracks, `min-width: 0` on flex children holding text or tables, `width: 100%` instead of `100vw`, and `100dvh` instead of `100vh`. Size text containers with `max-width` / `min-height` so translations can grow without clipping critical actions.

### Surfaces and icons

- When nested surfaces share an even inset (`<= 24px` padding), set `outer radius = inner radius + padding + border width`.
- Use shadows for elevation and borders for structure (dividers, table cells, selected states, form inputs). Keep `border: 1px solid transparent` alongside shadow rings so forced-colors mode still draws an edge.
- Outline content images with a `1px` inset pure neutral (`oklch(0 0 0 / 0.1)` light, `oklch(1 0 0 / 0.1)` dark), never a tinted slate/accent edge; skip transparent logos and illustrations.
- Add `overscroll-behavior: contain` on scrollable dialogs, drawers, and menus, and scope hover-only styles to `@media (hover: hover)`.
- Use one icon library per surface with `currentColor`, stroke matched to adjacent text weight (`1.5px` at 400 up to `2.5px` at 700), outline for default and filled for active, and mirror only directional icons in RTL.

### Typography and color

- Use unitless `line-height` (`1.1` display, `1.2`–`1.3` headings, `1.5`–`1.6` body, at least `1.4` for text wrapping 3+ lines).
- Keep text `>= 400` weight below `18px`, prose measure at `60–75ch`, iOS inputs `>= 16px`, `text-wrap: balance` on short headings, `text-wrap: pretty` on body copy, and `font-variant-numeric: tabular-nums` on timers, counters, prices, and table numbers.
- Truncate only with a way back to the full text (expand control, detail view, or keyboard-reachable tooltip).
- Use one neutral ramp, one accent ramp, and only status hues the product renders (each status hue at least 15 degrees of OKLCH hue away from the accent). Reference semantic role tokens (`--color-text-secondary`), never raw hex or primitive steps (`--blue-600`) inside components, and never borrow border tokens for text.
- Fill only one primary action per view, never rely on color alone for state, and verify contrast (`>= 4.5:1` for body and placeholder text, `>= 3:1` for large text `>= 18px` or bold `>= 14px` and input boundaries).

### Interface copy

- Start button labels with the action verb (`Save draft`, not `OK!`). Name icon-only buttons by action (`Delete project`, not `Trash icon`).
- Write link text that works out of context (`Read billing docs`, never `Click here` or two identical `Learn more` links).
- Label toggles for the ON state (`Send read receipts`, never `Don't send read receipts`).
- Write errors as concrete fixes beside the field that failed, without blame or `Oops!`. Prefer instant action + `Undo` over confirmation dialogs for frequent reversible actions, and build localized strings whole with placeholders and `Intl` formatting.

## Audit workflow

1. Inspect the screen, component, or diff against the eight smells above.
2. Delete unmotivated eyebrows, gradients, animations, nested wrapper cards, and static telemetry badges first.
3. Rewrite every visible string from the user's point of view, removing tech-stack leakage, hype verbs, redundant hints, and emojis.
4. Check layout, contrast, radii, icons, and responsive wrapping against [references/craft-checks.md](references/craft-checks.md) and the checklist below.

## Pre-ship checklist

| Check | Pass condition | Red flag |
| :--- | :--- | :--- |
| Motivation | Every animation, gradient, and border communicates state or hierarchy. | "It looked too plain without it." |
| Eyebrows | Monospace tags and numbers appear only for terminal output, code, or IDs. | `01 // OVERVIEW - ACTIVE` above an H2. |
| Telemetry | Badges and pills appear only for dynamic, critical, or non-default states. | Pulsing dots on static items; `Verified` badges on internal tools. |
| Leakage | Copy addresses the user's task, never the tech stack or prompt history. | *"Processed client-side in browser"* or *"Built with React hooks"*. |
| Copy voice | Direct, literal, verb-first controls and actionable inline errors. | *Elevate, Unleash, Supercharge, Seamless, Intuitive, Empower*. |
| Containers | Whitespace, shared edges, and type contrast structure the layout. | 12 identical rounded bordered cards on a rigid grid. |
| Iconography | Single-weight `currentColor` icons with dedicated functional meaning. | Emojis (`✨`, `🚀`, `🔥`) on headers or buttons. |
