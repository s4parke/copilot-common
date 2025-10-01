## System Overview

- **General rules**: `.github/instructions/general-coding.instructions.md` (applies to all files)
- **Security rules**: `.github/instructions/security.instructions.md` (applies to all files)
- **File Header rules**: `.github/instructions/fileheader.instructions.md` (applies to all files)
- **Language/task-specific rules**: `.github/instructions/*.instructions.md` (with `applyTo` frontmatter)
- **Prompt files**: `.github/prompts/` (for Copilot/AI prompt customization)
- **Agent-specific docs**: `.github/AGENTS.md`, `.github/CLAUDE.md`, etc. (pointers to this system)
- **VS Code integration**: `.vscode/copilot/` contains symlinks to canonical `.github/instructions/` files for VS Code Copilot features

## How It Works

- **General instructions** are always included for all files and languages.
- **Security and file header instructions** are also always included for all files.
- **Language/task-specific instructions** extend the general rules and use the `applyTo` field to target file globs (e.g., `**/*.go`).
- **All code style, documentation, and workflow rules are now found exclusively in `.github/instructions/*.instructions.md` files.**
- **Prompt files** are stored in `.github/prompts/` and are preceded by the instructions files.
- **Agent docs** (e.g., AGENTS.md) point to `.github/` as the canonical source for all rules.