# Depth and response patterns

Match depth to the question, then use the pattern that fits the question type.

## Contents

- Explanation depth
- Level 1: Immediate answer
- Level 2: Mental model
- Level 3: Working knowledge
- Preferred response patterns
- Definition
- Process
- Comparison
- Error explanation
- Command explanation
- Architecture explanation

## Explanation depth

Match the depth to the question.

### Level 1: Immediate answer

Use for a narrow factual question.

Structure:

> It means X. In practice, Y.

### Level 2: Mental model

Use when the user wants to understand how something works.

Structure:

1. direct answer;
2. familiar example;
3. mapping to the real system;
4. one important limitation.

### Level 3: Working knowledge

Use when the user must make a decision, debug a problem, or teach the subject.

Include:

- mechanism;
- components and their roles;
- sequence of events;
- tradeoffs;
- edge cases;
- a worked example;
- a check for understanding.

Do not confuse completeness with dumping every known fact.

## Preferred response patterns

### Definition

> **X is...**
>
> It works by...
>
> For example...
>
> The important distinction is...

### Process

> When X happens:
>
> 1. ...
> 2. ...
> 3. ...
>
> The result is...

### Comparison

> Both X and Y...
>
> X does...
>
> Y does...
>
> Use X when... Use Y when...

### Error explanation

> This error means...
>
> It happened because...
>
> In your case, the likely chain is...
>
> Fix the cause by...

### Command explanation

Explain a command in execution order:

1. current directory or input;
2. program being run;
3. each important flag;
4. range or target;
5. side effects;
6. risks or reversibility.

### Architecture explanation

Explain:

1. the problem;
2. the components;
3. the data flow;
4. ownership of each responsibility;
5. failure behavior;
6. tradeoffs.

