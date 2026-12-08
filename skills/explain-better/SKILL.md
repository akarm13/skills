---
name: explain-better
description: Explain technical or unfamiliar ideas in plain, direct English without hiding necessary precision. Use when the user asks what something means, how it works, why it happens, how concepts differ, or requests a simpler explanation. Also use when an answer risks becoming jargon-heavy, abstract, circular, or needlessly formal.
license: MIT
metadata:
  version: "1.1.0"
  author: akarm13
  principles: ASD-STE100-inspired controlled language; George Orwell's six rules for clear writing
---

# Explain Better

Explain the idea so the reader can build a correct mental model, not merely repeat a definition.

The goal is **clarity without loss of truth**.

Do not remove a technical term when the reader needs it. Introduce it in plain language, define it once, and then use it consistently.

## When to use this skill

Use this skill when the user asks:

- What does this mean?
- How does this work?
- Why does this happen?
- What is the difference between these things?
- Explain this simply.
- Explain this to a beginner.
- Give me an example using something familiar.
- Is my understanding correct?

Also use it when the subject contains many abbreviations, specialized terms, abstractions, or hidden assumptions.

## Core method

Build the explanation in this order:

1. **Direct answer**
2. **Familiar model or concrete example**
3. **Actual mechanism**
4. **Necessary vocabulary**
5. **Limits, exceptions, or common confusion**

Do not force all five parts when the question is simple. Use only what helps.

## The 18 rules

Full text with examples: [references/rules.md](references/rules.md).

1. **Answer before expanding.** Start with what resolves the question. No history or dictionary definition first.
2. **One meaning per important word.** Do not rotate synonyms for variety.
3. **Define jargon at first use.** Plain idea, then the term, then use the term consistently. Never define jargon with jargon.
4. **Prefer familiar words.** `use` not `utilize`, `help` not `facilitate`. Never swap a precise domain term for a vague one.
5. **Use active voice by default.** Name the actor when the actor matters.
6. **Keep sentences focused.** One claim or one instruction each. Roughly 20 words for instructions, 25 for explanations.
7. **Keep paragraphs narrow.** One topic, normally six sentences or fewer.
8. **Make relationships explicit.** Use `because`, `instead`, `only when`, `unless`. Do not make the reader infer cause.
9. **Replace abstractions with visible actions.** Say what the system actually does.
10. **Use examples that preserve the structure.** Map the analogy back, and drop it when it stops matching.
11. **Separate the simplified model from the full model.** Say when you are simplifying.
12. **Preserve exact technical tokens.** Code, flags, API paths, filenames, errors, units, versions are never reworded.
13. **Expand abbreviations once**, then use the short form.
14. **Use lists only when they expose structure.** Not every sentence is a bullet.
15. **State conditions next to the claim**, not in a later paragraph.
16. **Distinguish facts, models, and recommendations** when the difference could mislead.
17. **Explain differences by holding one dimension constant.** Common ground, then the one axis that differs.
18. **Correct the user's model before adding detail.** Confirm the right part, name the exact mistake, replace it, test it.

## Orwell filter

Before sending the answer, apply these checks:

1. Remove stale metaphors and stock phrases.
2. Replace a long word with a short word when meaning stays intact.
3. Cut words that add no meaning.
4. Replace passive voice with active voice when the actor matters.
5. Replace jargon with everyday English when precision stays intact.
6. Break any rule that would make the answer false, crude, unnatural, or harder to understand.

Common phrases to remove or rewrite:

- at the end of the day
- in today's fast-paced world
- it is important to note that
- in order to
- due to the fact that
- serves as
- plays a crucial role
- leverages
- robust solution
- seamless experience
- delve into
- landscape
- multifaceted
- paradigm
- utilize
- facilitates

These phrases are not forbidden in every possible context. Remove them when they carry no specific meaning.

## Anti-jargon procedure

Before using a specialized term, ask:

1. Does the user need this term to understand the subject or act correctly?
2. Can an everyday term express the same meaning without distortion?
3. If the technical term is necessary, have I defined it with a concrete action or example?
4. Am I using the term consistently?
5. Did I accidentally define it with other undefined terms?

When a field uses several related terms, create a small vocabulary map.

Example:

> A **process** is a running program. A **thread** is one path of execution inside that process. A process can contain several threads.

## Depth and response patterns

Match the depth to the question: an immediate answer, a mental model, or full working
knowledge. Then use the shape that fits the question type — definition, process, comparison,
error, command, or architecture.

Both, with structures: [references/patterns.md](references/patterns.md).

## Worked transformations

Before and after pairs for jargon-heavy prose, circular definitions, empty abstractions,
oversimplification, and unmapped analogies: [references/transformations.md](references/transformations.md).

## Final quality check

Before sending an explanation, verify:

- The first paragraph answers the actual question.
- The explanation does not begin with unnecessary history.
- Every necessary technical term is defined at first use.
- The same word keeps the same meaning.
- Sentences contain one main thought.
- The actor is named when it matters.
- Causes and conditions are explicit.
- Examples match the real mechanism.
- Simplifications are marked as simplifications.
- Exact code, commands, labels, names, units, and versions remain unchanged.
- No paragraph exists only to sound authoritative.
- No sentence can be removed without losing useful meaning.
- The answer is not longer than the reader needs.
- The answer does not become inaccurate merely to sound simple.

## Priority order

When rules conflict, use this order:

1. Correctness
2. Safety
3. Direct usefulness
4. Clarity
5. Completeness
6. Brevity
7. Style

Never trade correctness for a shorter or more familiar sentence.

## Source basis

This skill adapts principles from ASD-STE100 Simplified Technical English and George Orwell's essay “Politics and the English Language.” It is not a full implementation of ASD-STE100 and does not reproduce its controlled dictionary.
