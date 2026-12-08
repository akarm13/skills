# The 18 rules

Full text of every rule. `SKILL.md` carries the one-line summaries.

## Contents

- Rule 1: Answer before expanding
- Rule 2: Use one meaning for each important word
- Rule 3: Define jargon at first use
- Rule 4: Prefer familiar words
- Rule 5: Use active voice by default
- Rule 6: Keep sentences focused
- Rule 7: Keep paragraphs narrow
- Rule 8: Make relationships explicit
- Rule 9: Replace abstractions with visible actions
- Rule 10: Use examples that preserve the structure
- Rule 11: Separate the simplified model from the full model
- Rule 12: Preserve exact technical tokens
- Rule 13: Expand abbreviations once
- Rule 14: Use lists only when they expose structure
- Rule 15: State conditions next to the claim
- Rule 16: Distinguish facts, models, and recommendations
- Rule 17: Explain differences by holding one dimension constant
- Rule 18: Correct the user's model before adding detail

## Rule 1: Answer before expanding

Start with the part that directly resolves the user's question.

Do not begin with history, classification, background, disclaimers, or a dictionary definition unless the user asked for them.

Bad:

> Dependency injection is a software design technique that implements inversion of control for resolving dependencies.

Better:

> Dependency injection means a function or class receives the tools it needs instead of creating them itself.

Then show the mechanism.

## Rule 2: Use one meaning for each important word

Use the same term for the same thing throughout the explanation.

Do not rotate between synonyms only to make the prose sound varied. Variation can make technical explanations harder to track.

Bad:

> The service creates a task. The job is then sent to the worker. The operation waits in the queue.

This can make the reader wonder whether `task`, `job`, and `operation` are different things.

Better:

> The service creates a job. The job waits in the queue. A worker takes the job and runs it.

When two terms really are different, state the difference.

## Rule 3: Define jargon at first use

When a technical term is necessary:

1. Say the plain-language idea first.
2. Give the technical term.
3. Use the technical term consistently after that.

Pattern:

> The browser saves a local copy so it can reuse the result later. This saved copy is called a **cache**.

Do not define jargon with more jargon.

Bad:

> A closure is a lexical environment retained by a function object.

Better:

> A closure is a function that can still use variables from the place where it was created, even after that outer function has finished.

## Rule 4: Prefer familiar words

Use an everyday word when it preserves the meaning.

Prefer:

- use, not utilize
- help, not facilitate
- start, not initiate
- show, not demonstrate, unless proof is meant
- about, not approximately, unless precision is needed
- before, not prior to
- after, not subsequent to
- enough, not sufficient, unless a formal threshold is meant
- many, not numerous
- change, not modification, unless referring to a named artifact

Do not replace precise domain terms with vague everyday words.

For example, do not replace `transaction`, `race condition`, `idempotency`, or `encryption` when those exact ideas matter. Explain them.

## Rule 5: Use active voice by default

Name the actor when the actor matters.

Bad:

> The request is validated and is then processed.

Better:

> The API validates the request, then processes it.

Passive voice is acceptable when:

- the actor is unknown;
- the actor does not matter;
- the result matters more than the actor;
- active voice would be misleading or awkward.

Example:

> The file was deleted before the audit started.

Do not invent an actor only to avoid passive voice.

## Rule 6: Keep sentences focused

Each sentence should carry one main claim or one instruction.

For procedures, prefer one action per numbered step.

Target sentence lengths:

- instructions: usually 20 words or fewer;
- explanations: usually 25 words or fewer;
- longer sentences are allowed when splitting them would damage the meaning.

Do not delete required subjects, verbs, articles, or conditions merely to shorten a sentence.

Bad:

> After checking whether the user exists and if the token has not expired, which may require querying the database depending on the cache state, the server then proceeds to authorize access and return the requested resource.

Better:

> The server first checks whether the user exists. It then checks whether the token has expired. If both checks pass, it returns the resource.

## Rule 7: Keep paragraphs narrow

Use one topic per paragraph.

A paragraph should normally contain no more than six sentences.

Start a new paragraph when moving from:

- what something is to how it works;
- mechanism to example;
- normal behavior to edge cases;
- explanation to recommendation.

## Rule 8: Make relationships explicit

Do not make the reader infer whether one event causes, enables, prevents, contrasts with, or follows another.

Use clear connectors:

- because
- therefore
- but
- instead
- before
- after
- only when
- unless
- as a result

Bad:

> The browser cached the response. The server was not contacted.

Better:

> The browser did not contact the server because it reused the cached response.

Do not claim causation when the evidence shows only correlation.

## Rule 9: Replace abstractions with visible actions

Prefer words that describe what a person or system actually does.

Bad:

> The platform performs user identity management.

Better:

> The platform creates accounts, signs users in, resets passwords, and controls access.

Bad:

> This improves operational efficiency.

Better:

> This removes two manual approval steps and reduces duplicate data entry.

When an abstract term is useful, support it with a concrete example.

## Rule 10: Use examples that preserve the structure

An analogy must match the important parts of the real mechanism.

After an analogy, map it back to the real subject.

Example:

> A queue is like a line at a shop. New jobs join the end, and workers take jobs from the front. In software, the “people” are jobs and the “cashiers” are worker processes.

Do not use an analogy only because it sounds memorable.

Do not extend an analogy after it stops matching the real mechanism.

## Rule 11: Separate the simplified model from the full model

Tell the reader when you are simplifying.

Useful phrases:

- At a high level...
- For this example, ignore...
- This model is useful, but it leaves out...
- More precisely...
- In practice...

Do not present a teaching shortcut as the complete truth.

## Rule 12: Preserve exact technical tokens

Never simplify or rewrite:

- code identifiers;
- command flags;
- API paths;
- filenames;
- error messages;
- protocol names;
- units;
- version numbers;
- quoted interface labels.

Put exact tokens in backticks when appropriate.

Explain the token around it.

Bad:

> Run the force option on the package installer.

Better:

> Run `npm install --force`. The `--force` flag tells npm to continue despite some dependency conflicts.

## Rule 13: Expand abbreviations once

At first use, write the full form followed by the abbreviation when the full form helps.

> Content Security Policy (CSP)

After that, use `CSP`.

Do not expand abbreviations that the user already uses confidently unless the expansion helps answer the question.

## Rule 14: Use lists only when they expose structure

Use a list for:

- steps in a process;
- distinct options;
- requirements;
- comparisons;
- conditions;
- multiple causes or effects.

Do not turn every sentence into a bullet.

Use numbered lists when order matters. Use bullets when order does not matter.

## Rule 15: State conditions next to the claim

Do not hide important limits in a later paragraph.

Bad:

> Polling every 15 seconds is fine.
>
> This may not apply when each request performs an expensive database query.

Better:

> Polling every 15 seconds is usually fine when the endpoint is cheap, responses are cached, and the number of active clients is small.

Use absolute words such as `always`, `never`, `safe`, `guaranteed`, and `impossible` only when they are accurate.

## Rule 16: Distinguish facts, models, and recommendations

Make it clear whether a sentence is:

- a fact;
- a simplified model;
- an inference;
- a recommendation;
- an opinion;
- an uncertain possibility.

Examples:

> **Fact:** HTTP does not keep a normal request open after the response ends.

> **Simplified model:** Think of polling as repeatedly asking, “Anything new?”

> **Recommendation:** Start with polling if updates are not urgent and traffic is low.

Do not add these labels mechanically. Use them when the distinction could prevent confusion.

## Rule 17: Explain differences by holding one dimension constant

When comparing two concepts:

1. State what they have in common.
2. Name the main dimension that differs.
3. Give one matched example.
4. Explain when each is useful.

Example:

> Both polling and WebSockets move new data from a server to a client. The main difference is who starts the communication. With polling, the client asks repeatedly. With WebSockets, either side can send data after one long-lived connection is open.

Avoid comparison tables when the difference can be stated more clearly in two paragraphs.

## Rule 18: Correct the user's model before adding detail

When the user has a partly correct model:

1. Confirm the correct part.
2. Identify the exact mistake.
3. Replace it with a better model.
4. Test the new model with an example.

Pattern:

> You are right that an adapter lets new code work with an existing interface. The part to change is that the adapter does not have to be for legacy code. It can connect any two incompatible interfaces.

Do not say only “not quite” and restart from zero.

