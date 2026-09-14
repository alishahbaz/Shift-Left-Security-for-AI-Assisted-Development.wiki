# Quick Checklist

[Home](./README.md) | [Principle 1](./Principle-1-Trust-the-Outcome.md) | [Glossary](./Glossary.md)

Use this checklist for AI-assisted development.

## Before generation

- [ ] The business intent is clear.
- [ ] The required permissions are defined.
- [ ] Sensitive data rules are stated.
- [ ] Business rules are explicit.
- [ ] The expected outcome is defined.

## During generation

- [ ] Security checks run early and often.
- [ ] Static analysis is included.
- [ ] Dynamic tests are included.
- [ ] Secrets scanning is enabled.
- [ ] Policy validation is automated.
- [ ] New dependencies are tracked immediately.

## After generation

- [ ] The code is reviewed for permissions and least privilege.
- [ ] Sensitive data handling is validated.
- [ ] Failure behavior is checked.
- [ ] Input handling is checked.
- [ ] Dependencies are reviewed for reputation, vulnerabilities, and licensing.
- [ ] The solution is checked against original intent.

## In production

- [ ] Vulnerability monitoring is active.
- [ ] Dependency monitoring is active.
- [ ] Patching and revalidation are tracked.
- [ ] Runtime behavior is monitored.
- [ ] Policy compliance is continuously enforced.
- [ ] Changes are revalidated after deployment.

## For agentic workflows

- [ ] Guardrails are defined.
- [ ] Agent identity is established.
- [ ] Access is least-privilege.
- [ ] Actions are auditable.
- [ ] Human-in-the-loop approval exists for high-risk actions.
- [ ] Monitoring can detect abnormal behavior.

[< Previous: Conclusion](./Conclusion.md) | [Next: Glossary >](./Glossary.md)
