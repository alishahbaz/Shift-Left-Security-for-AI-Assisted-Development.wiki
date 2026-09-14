# Principle 4: Validate Intent and Business Rules

[Home](./README.md) | [Quick Checklist](./Quick-Checklist.md) | [Glossary](./Glossary.md)

## Simple idea

Many serious security issues are not caused by poor coding practices.

They are caused by **incorrect assumptions**.

## The deeper question

It is not enough to ask:

- Does the code work?

You also have to ask:

- Who should actually access the data?
- What actions are allowed?
- What business rules apply?
- What information must remain protected?
- Did the AI solve the right problem in the right way?

## Example

An AI-generated workflow may correctly process financial data.

But it may also expose that information to users who should never see it.

That is not mainly a coding problem.

It is an **intent problem**.

## The King Midas lesson

In Greek mythology, King Midas wished that everything he touched would turn to gold.

He got his wish, but nearly starved, because you cannot eat gold.

The same idea applies here:

AI can produce increasingly sophisticated code at machine speed, but developers are still responsible for validating that the output is appropriate, safe, and aligned with intent.

## Diagram

```mermaid
flowchart LR
  A["Business intent"] --> B["Prompt requirements"]
  B --> C["AI generated workflow"]
  C --> D{"Right problem and right way?"}
  D -->|No| E["Security policy violation"]
  D -->|Yes| F["Validated outcome"]
```

## What this means for developers

With AI, you are no longer only reviewing code quality.

You are reviewing whether the AI solved:

- The right problem
- For the right users
- With the right permissions
- Under the right business rules
- In the right way

## Checklist

- [ ] The business intent is clearly documented.
- [ ] The prompt or requirements explicitly state access boundaries.
- [ ] Sensitive data rules are defined before generation.
- [ ] Business rules are checked, not assumed.
- [ ] The generated solution is validated against the original intent.
- [ ] “Technically correct” is not treated as the same as “secure and appropriate.”

[< Previous: Principle 3](./Principle-3-Validate-Dependencies.md) | [Next: Principle 5 >](./Principle-5-Continuous-Security.md)
