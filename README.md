# Agent Skills

Reusable agent skills for reviewing plans and code, designing interfaces, handing off work, cleaning up a target, and tutoring.

## Skills

| Skill | Invocation | What it does |
| --- | --- | --- |
| [`break-this`](skills/break-this/SKILL.md) | Automatic or explicit | Stress-tests code, designs, plans, and assumptions. Ranks findings and distinguishes verified issues from hypothetical risks. |
| [`frontend-design`](skills/frontend-design/SKILL.md) | Automatic or explicit | Guides the design or redesign of an interface, with an emphasis on typography, visual direction, and intentional design choices. |
| [`grill-me`](skills/grill-me/SKILL.md) | Explicit only | Challenges a plan or idea one question at a time, offering a recommended answer and explaining why. |
| [`handoff`](skills/handoff/SKILL.md) | Explicit only | Condenses the current conversation into a handoff document another session can use to pick up the work. |
| [`nuke`](skills/nuke/SKILL.md) | Automatic or explicit | Removes a specified target and its associated remnants. Skill selection does not grant permission to delete anything. |
| [`socratic-tutor`](skills/socratic-tutor/SKILL.md) | Automatic or explicit | Runs a structured tutoring session with a diagnostic, a skill map, spaced review, and a final assessment. It's for requests to teach, quiz, or drill, not one-off explanations. |

## Using a skill

Once a skill is available in your agent, invoke it by name and include the context it needs. For example: “Use `grill-me` to stress-test this rollout plan” or “Use `handoff` to prepare the next session to finish the migration.”

- **Automatic or explicit:** The agent may select the skill when its description matches the request, or you can invoke it by name.
- **Explicit only:** Invoke the skill yourself; the agent should not select it implicitly.

Each skill lives in `skills/<name>/`. Its `SKILL.md` contains the description, instructions, and `disable-model-invocation` flag. Its `agents/openai.yaml` contains display metadata and the corresponding `allow_implicit_invocation` policy. The two flags have opposite meanings and should stay in sync.

## License

See [LICENSE](LICENSE).
