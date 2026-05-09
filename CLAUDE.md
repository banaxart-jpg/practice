# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

- **GitHub**: `banaxart-jpg/practice`
- **Status**: Empty — no source files, build system, test framework, or project structure have been committed yet.

Update this file as the project takes shape. Add build/lint/test commands, architecture notes, and conventions once they are established.

---

## Git Workflow

### Branches

- Feature work for AI-assisted tasks uses the naming pattern `claude/<short-description>-<id>` (e.g., `claude/add-claude-documentation-HK5fS`).
- Never push directly to `main`/`master` without explicit permission.
- Always use `git push -u origin <branch-name>` when pushing.

### Commits

- Write concise, descriptive commit messages in the imperative mood ("Add feature", "Fix bug", not "Added" or "Fixing").
- Each Claude Code session appends a session URL to commit messages for traceability.
- Prefer small, focused commits over large omnibus changes.

### Pull Requests

- Do **not** create a pull request unless the user explicitly requests one.
- PR titles should be under 70 characters; use the body for details.

---

## Development Conventions (to be populated)

Once the project has a defined language, framework, and tooling, document the following here:

### Build

```
# e.g., npm run build / make / cargo build
```

### Lint

```
# e.g., npm run lint / flake8 . / cargo clippy
```

### Test

```
# e.g., npm test / pytest / cargo test
```

### Code Style

- Document formatting tools (Prettier, Black, rustfmt, etc.) and any project-specific rules here.

---

## Architecture (to be populated)

Describe the high-level directory layout, key modules, and data flow once the project has structure. Example template:

```
src/
  core/      # Domain logic
  api/       # External-facing interfaces
  utils/     # Shared helpers
tests/       # Test suites
```

---

## AI Assistant Guidelines

- **Read this file first** at the start of every session to understand current project state.
- **Update this file** whenever significant structure, tooling, or conventions are added.
- Do not add abstractions or refactors beyond what the task requires.
- Do not add comments that explain *what* code does — only add them when the *why* is non-obvious.
- Validate only at system boundaries (user input, external APIs); trust internal code and framework guarantees.
- Check reversibility and blast radius before any destructive git operation; confirm with the user when in doubt.
