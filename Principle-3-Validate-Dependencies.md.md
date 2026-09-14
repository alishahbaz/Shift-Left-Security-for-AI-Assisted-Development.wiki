# Principle 3: Validate Dependencies as Part of Generation

[Home](./README.md) | [Quick Checklist](./Quick-Checklist.md) | [Glossary](./Glossary.md)

## Simple idea

AI does not just create code.

It also introduces **dependencies**.

Those dependencies can include:

- New packages
- New libraries
- New services
- New integrations

Every dependency adds capability, but it also adds risk.

## Why this matters

Developers often focus on reviewing generated source code while overlooking what that code depends on.

Many security incidents come from the software supply chain, not just the application logic itself.

So generated dependencies should receive the same level of scrutiny as the generated code.

## Diagram

```mermaid
flowchart TD
  A["AI generated solution"] --> B["Source code"]
  A --> C["Dependencies"]
  C --> D["Packages"]
  C --> E["Libraries"]
  C --> F["Services"]
  C --> G["Integrations"]
  B --> H["Validate code"]
  C --> I["Validate supply chain"]
  H --> J["Secure generation"]
  I --> J
```

## What to validate

For every dependency, ask:

- Is the package reputable?
- Does it have known vulnerabilities?
- Is the license compatible?
- Is the source trustworthy?
- Does it meet organizational standards?
- Is it still maintained?
- Does it introduce unnecessary risk?

## Key idea

In AI-assisted development, dependency validation is not optional.

It is part of secure code generation.

## Checklist

- [ ] All newly added dependencies are listed and reviewed.
- [ ] Package reputation is checked.
- [ ] Known vulnerabilities are reviewed.
- [ ] License compatibility is confirmed.
- [ ] Source integrity and trustworthiness are validated.
- [ ] Dependencies meet organizational standards.
- [ ] A patching or update plan exists.

[< Previous: Principle 2](./Principle-2-Security-During-Development.md) | [Next: Principle 4 >](./Principle-4-Validate-Intent.md)
