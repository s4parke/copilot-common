---
applyTo: "**"
description: "General coding, documentation, and workflow rules for all files."
---
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
---
applyTo: "**"
description: |
  These rules apply to all files and
  languages unless overridden by a more specific instructions file. For
  details, see the main documentation in `.github/copilot-instructions.md`.
---
<!-- prettier-ignore-end -->
<!-- markdownlint-enable -->

# General Coding Instructions

These instructions are the canonical source for all Copilot/AI agent coding,
documentation, and workflow rules in this repository. They are referenced by
language- and task-specific instructions, and are always included by default in
Copilot customization.

- Follow language/framework-specific style and workflow rules in
  `.github/instructions/*.instructions.md` files. These are the only canonical
  source for code style, documentation, and workflow rules for each language or
  framework.
- Document all code, classes, functions, and tests extensively, using the
  appropriate style for the language.
- Use the Arrange-Act-Assert pattern for tests.
- Do not duplicate rules; reference this file from more specific instructions.
- **ALWAYS check before doing:** Before creating files, running operations, or
  executing scripts, always check current state first. Make all scripts and
  operations idempotent by checking if the desired state already exists before
  making changes.

For more details and the full system, see
[copilot-instructions.md](../copilot-instructions.md).
