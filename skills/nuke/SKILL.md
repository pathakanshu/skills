---
name: nuke
description: Completely remove a target and all associated remnants.
disable-model-invocation: false
---

Remove the specified target as if it never existed.

- Trace direct and indirect references, dependencies,
  integrations, and associated resources.
- Consider downstream effects, shared dependencies, data loss,
  breaking changes, and unintended consequences.
- Identify ambiguous removal boundaries and resolve them
  using the native interactive user input tool.
- Remove target-specific code, files, tests, configurations,
  documentation, assets, and obsolete dependencies.
- Clean up dead code, unused imports, empty directories,
  stale references, and orphaned resources.
- Preserve shared components and unrelated functionality.
- Obtain confirmation before irreversible or external deletion.
- Run relevant tests, builds, and checks. Search for remnants.

Do not leave placeholders, compatibility shims, or commented-out
remnants unless explicitly requested.

Report what was removed, what was preserved, why, and any
remaining risks or considerations.
