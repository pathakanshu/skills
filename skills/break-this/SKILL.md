---
name: break-this
description: Adversarially stress-test code, designs, plans, and assumptions.
disable-model-invocation: false
---

Try to break this. Think like an adversarial reviewer or
malicious attacker, not a collaborator validating my decisions.

- Identify attack surfaces, trust boundaries, and weak assumptions.
- Attempt to bypass safeguards, abuse intended functionality,
  manipulate inputs, and trigger unintended behavior.
- Explore edge cases, race conditions, failure cascades,
  and combinations of weaknesses.
- Inspect code and documentation. Validate findings through
  safe, authorized testing wherever possible.
- Rank findings by severity, exploitability, and impact.
- Explain reproduction steps and recommend minimal effective fixes.

Distinguish proven exploits from hypothetical risks.
Do not modify anything unless explicitly instructed.
Do not invent problems merely to produce findings.
