---
name: no-ui-slop
description: >-
  Audit and eliminate LLM UI slop when designing, building, reviewing, or
  polishing web, mobile, or admin interfaces and user-facing UI copy. Use
  whenever creating new screens, reviewing UI diffs, or stripping unmotivated
  chrome, fake telemetry, context leakage, and generic AI aesthetics.
---

# No UI Slop

Visual flourish and layout exist only to orient the user, communicate state, and reduce cognitive friction. If a design choice only exists to announce that the creator knew how to make it, delete it.

Ask before keeping any animation, gradient, border, badge, or label: *"Does this communicate a state change or guide attention to a high-priority action?"* When the answer is no, cut it.

## Why LLM UI Slop Happens

Watch for the three failure modes behind AI-generated clutter:

1. **Distributional convergence** defaults to the 2019–2024 template mean (purple gradients, rounded bordered cards, Inter font, 3-column feature grids).
2. **RLHF flamboyance** rewards flashy decorative badges and startup slogans over quiet functional restraint.
3. **Context leakage** bleeds implementation notes, build tools, prompt constraints, database field names, or server queue states into user-facing copy.

## The Eight UI Smells and Fixes

### 1. Monospace eyebrows and tactical furniture

- Smell: uppercase, tracking-spaced monospace tags stamped above headers or cards (`01 — FUNCTION, NOT FORM // ACTIVE | 37 UNITS`, `// SYSTEM STATUS: OPTIMAL`).
- Fix: delete the eyebrow. Let plain headings (`Project Settings`) carry the section. Keep monospace strictly for genuine terminal output, code, IDs, or serial numbers.

### 2. Context leakage in copy and headers

- Smell: surfacing build tools, architectural details, prompt goals, database names, or internal server states to users (*"100% Client-Side WebAssembly Processing"*, *"Real services, no mocks"*, *"Your upload is in the queue"*, *"Not processed yet"*, `[Save 3 contacts as known people]` from `relation: known`).
- Fix: read every string as the person using the tool. Delete anything describing how you built it rather than what they need to do.

### 3. Pulsing badges and fake telemetry

- Smell: pulsing green or blue radar dots and static `ACTIVE`, `VERIFIED`, `LIVE`, `SYNCED`, or `SYSTEM READY` pills on perpetual states or static pages.
- Fix: reserve badges for exceptional or non-default states (`DISCONNECTED`, `ERROR`, `SYNCING (3 items left)`). Never animate a badge unless it reflects an actual in-flight background process.

### 4. Generic purple and aurora monoculture

- Smell: unprovoked `#6366f1` / `#8b5cf6` indigo-violet primary buttons, 135-degree diagonal gradients, and blurry background aurora blobs.
- Fix: ground the palette in high-contrast neutrals with one deliberate brand accent. Use a flat solid color wherever a gradient adds no meaning.

### 5. "Fingernail" cards and card inception

- Smell: curved top-edge pill tabs ("fingernails") or nested bordered boxes inside uniform `repeat(auto-fit, minmax(280px, 1fr))` grids (`border rounded-xl p-4 shadow-sm` around every group).
- Fix: separate content with whitespace, divider rules, and typographic hierarchy. Give the primary workspace visual weight and keep secondary details compact.

### 6. Emoji and icon over-decoration

- Smell: emoji prefixes on headings, nav links, or bullets (`🚀 Fast Performance`, `✨ Smart Workflows`, `💡 Pro Tip`).
- Fix: ban emojis in UI controls and headings. Use one consistent, single-weight icon set only where an icon adds functional clarity.

### 7. Performative marketing copy ("study-group slop")

- Smell: hype verbs (*Elevate, Supercharge, Unleash, Streamline, Empower, Unlock, Transform*), empty contrasts (*"It's not just a dashboard — it's your command center"*), login slogan stacks, hints that repeat the button label (`[Add a reference]` *"Add a reference to something..."*), and instruction labels on disabled buttons (`[Select items to import]`).
- Fix: write literal, plain-spoken copy (see `explain-better` for deeper plain-English writing rules):
  - Bad: *"Supercharge your team's velocity with next-generation issue tracking."* → Good: *"Assign bugs, track progress, and ship updates."*
  - Bad: *"Welcome back, Alex! ✨ Ready to unleash today's potential?"* → Good: *"Projects"* or *"Open Tasks"*.
  - Bad: `[Add a reference]` plus a redundant explanation sentence → Good: `[Add a known value]` with no sentence.

### 8. Second-order "tasteful AI" trap

- Smell: over-correcting away from Tailwind purple straight into warm oatmeal paper (`#FBF9F5`), high-contrast editorial serifs (Fraunces, Playfair, Cormorant) paired with JetBrains Mono, terracotta/clay/sage accents, and `//` headings regardless of domain.
- Fix: match the visual language to the actual medium and task rather than swapping one template cliché for another.

## Audit Workflow

1. Inspect the target screen, component, or diff against the eight smells above.
2. Delete unmotivated borders, eyebrows, gradients, animations, and static telemetry badges before adding new styles.
3. Rewrite every visible string from the user's point of view, removing tech-stack leakage, hype verbs, redundant hints, and emojis (deferring to `explain-better` when technical clarity needs deeper rewrites).
4. Check layout hierarchy: replace nested wrapper cards with spacing, dividers, and clear type scale, then verify against the checklist below.

## Pre-Ship Checklist (The Filmmaker's Rulebook)

| Check | Pass Condition | Red Flag |
| :--- | :--- | :--- |
| Motivation | Every animation, gradient, and border communicates state or hierarchy. | "It looked too plain without it." |
| Eyebrows | Monospace tags and numbers appear only for terminal output or serial numbers. | `01 // OVERVIEW - ACTIVE` above an H2. |
| Telemetry | Badges and pills appear only for dynamic, critical, or non-default states. | Pulsing dots on static items; `Verified` badges on internal tools. |
| Leakage | Copy addresses the user's task, never the tech stack or prompt history. | *"Processed client-side in browser"* or *"Built with React hooks"*. |
| Copy Voice | Direct, plain-spoken, functional nouns and verbs. | *Elevate, Unleash, Supercharge, Seamless, Intuitive, Empower*. |
| Containers | Whitespace and type contrast structure the layout. | 12 identical rounded bordered cards on a rigid grid. |
| Iconography | Consistent monochrome or single-palette icons with functional meaning. | Emojis (`✨`, `🚀`, `🔥`) on headers or buttons. |
