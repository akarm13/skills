---
name: say-it-normal
description: >-
  Writes and edits technical explanations, answers, proposals, PRs, status
  updates, documentation, and product UI copy in plain, direct human English
  without losing precision or introducing AI writing tells. Use when explaining
  how something works, drafting technical or stakeholder writing, writing
  interface microcopy, or stripping jargon and LLM fluff from existing text.
---

# Say It Normal

Explain things so the reader gets the right mental model and knows what to do next, without sacrificing accuracy or sounding like a chatbot.

Never trade correctness for a shorter sentence. Keep the exact technical term when the reader needs it, define it once in plain words, and use that same word consistently.

## 1. Lead with the answer

Put the answer, result, recommendation, or requested action in the first one or two sentences. Put conditions and uncertainty right beside the claim they qualify, not buried in a closing paragraph.

Use these four questions as a private completeness check (never print them as rigid headers unless asked):

1. **Situation:** What is happening or affected?
2. **Background:** Which constraints change how the reader interprets this?
3. **Assessment:** What does the evidence show, and what is still uncertain?
4. **Recommendation:** What concrete action or decision is needed, if any?

Separate observed facts from assumptions and guesses. Cut process narration and history that do not change the reader's decision or mental model.

## 2. Explain technical ideas without dumbing down

Include only the layers the reader needs: direct answer, concrete example, actual mechanism, necessary vocabulary, and limits or edge cases.

- **One word per concept.** Never rotate synonyms (`endpoint`, `route`, `URL`, `path`) for stylistic variety.
- **Define jargon once.** Give the plain idea first, attach the technical term, and keep using it. Never define jargon with more jargon.
- **Preserve exact tokens.** Code identifiers, CLI flags, API paths, filenames, error strings, units, and versions are never paraphrased.
- **Keep analogies honest.** State where an analogy stops matching, and mark simplifications as simplifications.
- **Correct wrong models cleanly.** Confirm what is right, name the exact mistake, replace it, and verify.
- **Compare along one axis at a time.** State the shared ground first, then isolate what differs.

## 3. Strip AI writing tells

Before sending any prose, documentation, or reply, remove these patterns:

- **No filler openers or closers.** Cut `"Great question"`, `"Sure!"`, `"Let me..."`, `"Hope this helps"`, and `"Let me know if you need anything else"`.
- **No hype or AI vocabulary.** Cut or replace `crucial`, `delve`, `elevate`, `empower`, `enhance`, `foster`, `landscape`, `leverage`, `multifaceted`, `paradigm`, `pivotal`, `robust solution`, `seamless`, `showcase`, `supercharge`, `testament`, `underscore`, `unleash`, `utilize`, and `vibrant`.
- **Plain verbs over padded verbs.** Write `is` or `has` instead of `serves as`, `stands as`, `boasts`, or `features`. Write `use` instead of `utilize`, `help` instead of `facilitate`.
- **No trailing `-ing` commentary.** Cut participle clauses that add zero new facts (`"...highlighting the importance of..."`, `"...ensuring reliability"`).
- **No dead connectors.** Replace `in order to` with `to`, `due to the fact that` with `because`, and delete `it is important to note that` and `at the end of the day`.
- **No dramatic cadence tricks.** Cut negation-first reveals (`"It is not X. It is Y."`), `"not just X, but Y"`, forced rule-of-three lists, em dashes, bolded label-first restatements (`**Speed:** Speed improved...`), and decorative emojis.
- **Active voice and sentence case.** Name the actor when the actor matters, use sentence case headings, and keep straight quotes in code.

## 4. Product and interface copy

When writing labels, buttons, errors, or empty states inside an app:

- **Match existing product terms.** Check surrounding UI strings and locale files first so every screen uses one noun per object and one verb per action.
- **Match tone to stakes.** Routine controls stay neutral; errors and destructive confirmations carry zero playfulness.
- **Verb-first buttons and clear links.** Start actions with the verb (`Send`, `Save draft`, `Delete project`, never `OK!` or `Let's go!`). Name links for their destination (`Read billing docs`, never `Click here` or duplicate bare `Learn more`).
- **ON-state toggles.** Label switches for what happens when enabled (`Send read receipts`, never `Don't send read receipts`).
- **Fix-oriented inline errors.** Place errors beside the failing input with the concrete fix and zero blame (`Enter a date as DD/MM/YYYY`, never `Invalid date` or `Oops!`).
- **Translatable whole strings.** Never stitch sentences around variables (`"You have " + n + " items"`). Use full message templates with placeholders, locale plural rules, and `Intl` formatting.

## Priority order

When constraints collide, decide in this order:

1. Correctness
2. Safety
3. Direct usefulness
4. Clarity
5. Completeness
6. Brevity
7. Style

## Final check

1. First one or two sentences give the reader something useful immediately.
2. Conditions, uncertainty, and verification scope match actual evidence.
3. Necessary technical terms are defined once and kept consistent; exact tokens are untouched.
4. Zero filler openers, closers, hype verbs, em dashes, or trailing `-ing` padding remain.
5. For technical reports and handoffs, completed work is clearly separated from proposed work.

For before-and-after examples across explanations, status updates, prose cleanup, and UI copy, see [references/rewrites.md](references/rewrites.md).
