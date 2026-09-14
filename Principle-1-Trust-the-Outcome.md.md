# Principle 1: Trust the Outcome, Not Just the Generation

[Home](./README.md) | [Quick Checklist](./Quick-Checklist.md) | [Glossary](./Glossary.md)

## Simple idea

AI-generated code is not automatically trusted code.

It may look correct. It may compile, run, and pass tests. But that does not prove it is secure in the real world.

## Why this matters

The most dangerous problems are often the ones that are not visible in a simple code review:

- The code works, but it has more permissions than it should.
- The code runs, but it leaks sensitive data.
- The tests pass, but the system fails in an unsafe way.
- The solution is technically correct, but it violates a business rule.

## Diagram

```mermaid
flowchart TD
  A["AI generated code"] --> B["Looks correct"]
  B --> C["Compiles"]
  B --> D["Runs"]
  B --> E["Passes tests"]
  A --> F["Hidden risks"]
  F --> G["Over permissive access"]
  F --> H["Data leakage"]
  F --> I["Unsafe failure mode"]
  F --> J["Bad input handling"]
```

## What to validate

Ask more than “Does it work?”

Ask:

- **Permissions:** Does this component have only the access it needs?
- **Data handling:** Is sensitive data protected, minimized, and handled safely?
- **Failure behavior:** If authentication fails, what happens?
- **Input handling:** What happens with malformed or hostile input?
- **Outcome:** Does it produce the expected business result under real conditions?

## Example

An AI-generated service may correctly retrieve customer information from a database. That is not enough.

Also ask:

- Should it have access to **all** customer information?
- Could sensitive data be exposed to the wrong user?
- What happens if authentication fails?
- What happens if malformed data corrupts the database?

## Checklist

- [ ] The generated code has only the minimum permissions required.
- [ ] Sensitive data is masked, encrypted, or minimized where appropriate.
- [ ] Failure paths are safe and do not expose data or leave the system open.
- [ ] Malformed input is handled without causing corruption or leakage.
- [ ] The expected business outcome is validated, not just the technical output.

[< Previous: Home](./README.md) | [Next: Principle 2 >](./Principle-2-Security-During-Development.md)
