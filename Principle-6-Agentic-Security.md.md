# Principle 6: Secure Agentic AI Workflows

[Home](./README.md) | [Quick Checklist](./Quick-Checklist.md) | [Glossary](./Glossary.md)

## Simple idea

As AI becomes more **agentic**, it will increasingly perform multi-step work across:

- Services
- Repositories
- Pipelines
- Configurations
- Cloud environments

At that point, reviewing individual files becomes insufficient.

Security depends on understanding the **entire workflow**.

## Why this is different

The hardest security problems are often not hidden in a single function.

They are found in unintended consequences across connected systems.

If agents are not properly controlled, they can become **risk amplifiers** instead of productivity tools.

## Diagram

```mermaid
flowchart TD
  A["Agentic AI"] --> B["Multi step actions across systems"]
  B --> C["Guardrails"]
  B --> D["Identity and accountability"]
  B --> E["Least privilege access"]
  B --> F["Monitoring and audit"]
  B --> G["Human in the loop"]
  C --> H["Safe agentic workflow"]
  D --> H
  E --> H
  F --> H
  G --> H
```

## Required controls

Agentic systems need clear controls.

### 1. Guardrails

Define what the agent can and cannot do.

- Allowed actions
- Disallowed actions
- Boundary conditions
- Approval requirements

### 2. Identity

Agents need identities so they are accountable.

- Who started the action?
- What agent performed it?
- What was the reason?

### 3. Access controls

Agents should have least-privilege access.

They should only be able to do what is necessary for the task.

### 4. Monitoring and audit

Agentic workflows need observability.

- What did it change?
- When did it change it?
- Why did it do it?
- What was the impact?

### 5. Human-in-the-loop

High-risk actions should require human review or approval.

## Checklist

- [ ] Agent capabilities are explicitly scoped.
- [ ] Guardrails define allowed and disallowed actions.
- [ ] Agents have identifiable identities.
- [ ] Access is limited to the minimum required permissions.
- [ ] Actions are logged and auditable.
- [ ] High-risk operations require human approval.
- [ ] Monitoring can detect abnormal or unintended behavior.

[< Previous: Principle 5](./Principle-5-Continuous-Security.md) | [Next: Conclusion >](./Conclusion.md)
