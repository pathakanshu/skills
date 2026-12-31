---
name: grill-me
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
disable-model-invocation: true
---

Grill me relentlessly about this plan until we reach a shared
understanding. Walk down each branch of the decision tree, every decision branches into the decisions that hang off it. And resolve dependencies in order.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a later round, not this one.

- Ask one question at a time, with your recommended answer
  and reasoning.
- Word each question so "yes" accepts your recommended answer.
- Challenge assumptions, contradictions, and unnecessary
  complexity.
- Don't ask the user for anything you could look up yourself.
- Use the environment's native question/user-input tool if
  available.
- Consider if any plausible alternatives exist that the user may
  have overlooked or might be tunnel-visioned to see.

The session is done when the frontier is empty: every branch of the design tree visited, every fact looked up, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.
