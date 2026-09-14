# Shift-Left Security for AI-Assisted Development

> AI is changing software development faster than any technology shift in decades. Speed is the new default, but **trust is what creates value**.

## What this wiki is about

This wiki turns the idea of **shift-left security** into practical principles for teams using AI to generate code, tests, agents, and workflows.

The main idea is simple:

**Do not treat AI-generated output as automatically secure.**

You must validate:

- The **outcome**
- The **dependencies**
- The **intent**
- The **continuous behavior** of the system

## The core problem

- AI can produce a large amount of code quickly.
- AI-generated code can look correct, compile, run, and pass tests.
- Traditional security checks at the end of the release process are too slow and too late.
- AI also introduces new dependencies, agents, and complex workflows that increase risk.

## Core diagram

```mermaid
flowchart LR
  A["Developer prompt"] --> B["AI assisted development"]
  B --> C["Code agents workflows dependencies"]
  C --> D["Shift left security"]
  D --> E["Trust the outcome"]
  D --> F["Validate dependencies"]
  D --> G["Validate intent"]
  D --> H["Continuous validation"]
  E --> I["Trusted software"]
  F --> I
  G --> I
  H --> I
```

## The five principles

1. [Trust the outcome, not just the generation](./Principle-1-Trust-the-Outcome.md)
2. [Security starts during development](./Principle-2-Security-During-Development.md)
3. [Validate dependencies as part of generation](./Principle-3-Validate-Dependencies.md)
4. [Validate intent and business rules](./Principle-4-Validate-Intent.md)
5. [Security must be continuous](./Principle-5-Continuous-Security.md)

Plus one forward-looking principle:

6. [Secure agentic AI workflows](./Principle-6-Agentic-Security.md)

## Quick navigation

| Page | Purpose |
|---|---|
| [Principle 1: Trust the Outcome](./Principle-1-Trust-the-Outcome.md) | Why passing tests are not enough |
| [Principle 2: Security During Development](./Principle-2-Security-During-Development.md) | Why security must happen early and continuously |
| [Principle 3: Validate Dependencies](./Principle-3-Validate-Dependencies.md) | Why AI-generated dependencies need review |
| [Principle 4: Validate Intent](./Principle-4-Validate-Intent.md) | Why the right business problem matters |
| [Principle 5: Continuous Security](./Principle-5-Continuous-Security.md) | Why security never ends at release |
| [Principle 6: Agentic Security](./Principle-6-Agentic-Security.md) | How to control multi-step AI agents |
| [Conclusion](./Conclusion.md) | The new reality of secure AI-assisted development |
| [Quick Checklist](./Quick-Checklist.md) | Practical checks for daily use |
| [Glossary](./Glossary.md) | Key terms explained simply |

## Key takeaway

In AI-assisted development, the goal is no longer simply to review code.

The goal is to **confidently verify outcomes across a faster, larger, and more complex software lifecycle**.

In other words: **to the left, to the left.**
