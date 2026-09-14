# Principle 2: Security Starts During Development

[Home](./README.md) | [Quick Checklist](./Quick-Checklist.md) | [Glossary](./Glossary.md)

## Simple idea

Do not wait until the end of the project to secure the software.

Security should begin during development and continue through the whole lifecycle.

## Old model

Traditionally, many teams treated security as a final checkbox.

```mermaid
flowchart LR
  subgraph Before["Traditional"]
    A["Code written"] --> B["Build"] --> C["Test"] --> D["Commit"] --> E["Security review"]
  end
```

That model struggles even more when AI can generate code in seconds.

## New model

Shift-left security means validating while the code is being created.

```mermaid
flowchart LR
  subgraph ShiftLeft["Shift left"]
    F["Prompt design"] --> G["Generate edit"]
    G --> H["Static analysis"]
    G --> I["Dynamic tests"]
    G --> J["Secrets scan"]
    G --> K["Policy checks"]
    H --> L["Immediate feedback"]
    I --> L
    J --> L
    K --> L
  end
```

## Why earlier is cheaper

The earlier a problem is found, the cheaper it is to fix.

- Found early: usually cheap.
- Found after release: expensive.
- Found in production: very expensive.

Security bugs are not different from other bugs in this regard.

## What belongs in the loop

During AI-assisted development, security validation can include:

- Static source analysis
- Dynamic testing
- Penetration testing
- Secrets scanning
- Policy validation
- Compliance checks

The goal is to reduce unpleasant surprises later in the lifecycle.

## Checklist

- [ ] Security checks run while code is being generated or edited.
- [ ] Static analysis is automated in the development workflow.
- [ ] Dynamic tests cover expected and unexpected behavior.
- [ ] Secrets and credentials are scanned automatically.
- [ ] Policy and compliance rules are checked early.
- [ ] Developers receive feedback before code is committed or released.

[< Previous: Principle 1](./Principle-1-Trust-the-Outcome.md) | [Next: Principle 3 >](./Principle-3-Validate-Dependencies.md)