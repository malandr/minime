# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Python CLI and TUI application that connects to AI providers (Claude, GitHub Copilot, Gemini) via OAuth or provider-specific authentication, impersonating their respective CLIs. The app is equipped with tools, skills, and communication channel integrations (WhatsApp, Telegram).

**Core architecture principle**: Highly modular with dependency injection — every module must be independently replaceable.

## Expected Project Structure

```
docs/
├── requirements/        # All requirement files + REQ.md
├── plans/               # Planning documents
└── changes/             # Change records
CHANGES.md               # Mandatory changelog — ALL changes logged here
agents/                  # Agent instruction files (workflow rules)
src/                     # Application source (to be created)
tests/                   # Test suite (to be created)
```

## Critical Workflow Rules

**READ THESE BEFORE ANY WORK:**

- **Python Development** → `agents/python.instructions.md` — Modular design, dependency injection, design patterns, project structure
- **Branch Safety** → `agents/core.instructions.md` — Branch check, TDD enforcement, documentation requirements
- **TDD Workflow** → `agents/tdd.instructions.md` — Red-Green-Refactor cycle, test structure, coverage thresholds
- **Project Guidelines** → `agents/project.instructions.md` — Documentation structure, change logging, modular design

## Key Rules

- **Never commit to trunk** (`main`, `master`, `develop`, `sandbox*`, `sit*`) — always use topic branches
- **TDD is mandatory** — write tests FIRST, then implementation (Red-Green-Refactor)
- **Coverage thresholds**: Business logic 100%, overall 80%
- **Documentation is mandatory** — update `docs/` and `CHANGES.md` after every change
- **Branch naming**: `feat/`, `fix/`, `chore/`, `docs/`, `refactor/`, `test/` prefixes
- **Commit conventions**: Use conventional commits (`feat:`, `fix:`, `test:`, `refactor:`, `docs:`, `chore:`)

## Quick Reference

| Task | Reference |
|------|-----------|
| Python development, modularity, DI | `agents/python.instructions.md` |
| Starting work, branch strategy | `agents/core.instructions.md` |
| Writing tests and code | `agents/tdd.instructions.md` |
| Project structure and documentation | `agents/project.instructions.md` |
