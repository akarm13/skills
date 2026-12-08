---
name: is-it-normal
description: >-
  Runs a thorough UI and copy sanity audit on a git diff, pull request, route,
  or set of files, fixes clear AI slop, layout/token defects, and awkward copy
  directly, then re-verifies and reports what changed. Use when asked to audit
  and clean up a screen, component, branch, or pull request before shipping.
disable-model-invocation: true
---

# Is It Normal

Audit a target UI or copy surface, fix clear slop and craft defects directly, flag subjective or product decisions separately, and re-verify before reporting back.

## 1. Resolve scope

Pick the first matching target:

1. Explicit target named by the user (route, component, files, or PR number).
2. Uncommitted working-tree changes (`git status --short`).
3. Current branch commits ahead of the default branch (`git merge-base`).
4. If none of the above exists, ask the user which route or files to audit instead of scanning the entire repo.

Expand changed files to the rendered UI screens and translation/locale files they touch. Read full files, not skimmed diff hunks, so you do not flag issues fixed elsewhere in the file.

## 2. Load sibling rules if present

If `make-it-normal` or `say-it-normal` is installed in the current environment, read and apply them during this pass. If either is absent, apply the standalone rubric in [references/audit-rubric.md](references/audit-rubric.md) directly.

## 3. Audit across five passes

Inspect every file in scope (and the rendered page when a local dev server or browser tool is available):

1. **Slop and unmotivated chrome.** Monospace eyebrows (`01 // OVERVIEW`), context leakage (tech stack, DB field names, internal queue states), pulsing or static `ACTIVE`/`VERIFIED`/`LIVE` badges, unprovoked purple/aurora gradients, nested card inception, emojis in controls or headings, and oatmeal-serif "tasteful AI" clichés.
2. **Layout and responsive safety.** Group with whitespace first (gap between groups >= 2x gap inside), align to shared edges, keep one primary action per view, use logical CSS properties (`ms-*`, `me-*`, `text-start`) for RTL, prevent overflow (`minmax(0, 1fr)`, `min-w-0`, `width: 100%` not `100vw`, `100dvh` not `100vh`), and size text containers so translations can grow without clipping.
3. **Surfaces, typography, and tokens.** Concentric radii (`outer = inner + padding` up to `24px`), `border: 1px solid transparent` under shadow rings for forced-colors mode, `1px` inset neutral image outlines (`oklch(0 0 0 / 0.1)` light, `oklch(1 0 0 / 0.1)` dark), `overscroll-behavior: contain` on scrollable overlays, `@media (hover: hover)` for hover effects, unitless line-height, `tabular-nums` on changing metrics/tables, semantic role tokens (no raw hex or borrowed border tokens), >= 4.5:1 body contrast and >= 3:1 large text / input boundaries, and single-weight `currentColor` icons.
4. **Copy and voice.** Lead with the useful point, keep one noun per object and one verb per action, write verb-first buttons (`Save draft`, not `OK!`), destination-named links (no `Click here` or bare repeated `Learn more`), ON-state toggle labels, actionable inline errors without blame or `Oops!`, whole translatable messages with placeholders, and zero AI writing tells (hype verbs, em dashes, trailing `-ing` filler, chatbot padding, or negation-first reveals).
5. **Live render check (when available).** Inspect desktop and mobile viewports, RTL or dark/light themes if supported, and interactive states (hover, empty, loading, error). Mark any check you could not run as `Not verified`.

## 4. Fix directly vs. flag

Apply fixes directly without asking when the issue is unambiguous:

- Unmotivated eyebrows, emojis, pulsing static badges, or tech-stack leakage in copy
- Hype verbs, redundant hints next to buttons, inconsistent button casing, or AI writing tells
- Overflow, RTL physical-direction bugs, missing `overscroll-behavior: contain`, raw SVG hex fills, or undefined/borrowed semantic tokens
- Failing contrast or missing `tabular-nums` / unitless line-height using the project's existing tokens

Flag without editing when the change requires a product or design decision:

- Deliberate brand colors, typography, or layout identity choices
- Business logic, workflow changes, or removing user-facing features
- Missing legal, pricing, or domain-specific copy that you would have to invent

## 5. Re-verify and report

1. Run the project's relevant typecheck and lint commands after editing (and re-check the live page if a browser check was run).
2. Report concisely in three short blocks:
   - **Fixed:** file path + one-line summary of each applied fix (grouped by bug class).
   - **Flagged for decision:** at most 5 ranked items (`Blocker` / `Flag`) that need user input.
   - **Verified:** exact commands or browser checks run, plus `Not verified` for anything skipped.
