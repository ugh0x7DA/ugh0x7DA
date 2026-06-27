# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Status

This repository is in the **bootstrapping phase** — it currently contains no source code, configuration, or dependency files. The only committed file is this one. All active development branches use the `claude/` prefix (e.g. `claude/claude-md-docs-awwvn8`).

When source code is added, replace the placeholder sections below with real content.

---

## Build & Run Commands

> Not yet established. Once a stack is chosen, document here:
> - How to install dependencies (e.g. `npm install`, `pip install -r requirements.txt`)
> - How to build the project (e.g. `npm run build`, `make`)
> - How to start the development server or run the CLI

## Test Commands

> Not yet established. Once a test framework is chosen, document here:
> - Full test suite: e.g. `npm test` or `pytest`
> - Single test in isolation: e.g. `npm test -- --testPathPattern=foo` or `pytest tests/test_foo.py::test_bar`

## Lint & Format Commands

> Not yet established. Document the linter and formatter and how to invoke them, e.g.:
> - `npm run lint` / `eslint .`
> - `ruff check .` / `black .`

---

## Git Workflow

### Branching

- Active feature branches are prefixed with `claude/` (e.g. `claude/feature-name-hash`)
- The repository has no `main`/`master` branch yet; commits land on feature branches
- Do **not** push directly to another contributor's branch without explicit permission

### Committing

- Write commit messages in the imperative mood: `Add X`, `Fix Y`, `Remove Z`
- Keep the subject line under 72 characters
- Reference the task or issue in the body if relevant

### Pushing

- Always push with tracking: `git push -u origin <branch-name>`
- Retry on transient network failures with exponential backoff (2 s → 4 s → 8 s → 16 s, max 4 retries)

---

## Architecture Overview

> Not yet established. Once the stack is decided, document here:
> - High-level diagram or description of layers (frontend, backend, data, etc.)
> - How major components communicate (REST, gRPC, message queue, etc.)
> - Entry points and key directories

---

## Key Conventions

> Not yet established. Document here once patterns emerge:
> - File/directory naming rules
> - Module or package boundaries
> - Environment variable management (`.env`, secrets handling)
> - Code style rules not enforced by the linter

---

## AI Assistant Guidelines

When working in this repository as an AI assistant:

1. **Check this file first** before assuming any toolchain, framework, or convention.
2. **Do not generate placeholder code** or boilerplate files unless the user explicitly requests bootstrapping the project.
3. **Update this file** whenever a new toolchain, convention, or architectural decision is established — keep it current so future sessions don't have to re-derive context.
4. **Prefer small, reversible commits** while the project is in early flux.
5. **Confirm before destructive actions** — force-pushing, deleting branches, or resetting history requires explicit user approval.
6. **Do not create a pull request** unless the user explicitly asks for one.
