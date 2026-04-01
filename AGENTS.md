# Agent instructions — Portal

This file guides automated coding agents (Cursor, Copilot, etc.) working in this repository.

## Project

- **Name:** Portal
- **Stack:** Not yet defined in-repo; add language, framework, and package manager here as the project grows.

## Workflow

- **Default branch:** `main`
- **Feature work:** Use dedicated branches (e.g. `cursor/...`) and open PRs against `main` when applicable.
- **Commits:** Prefer small, focused commits with clear messages describing intent.

## Conventions for agents

- Read existing code and match style (naming, imports, formatting) before adding or changing files.
- Keep changes scoped to the task; avoid unrelated refactors or drive-by edits.
- Do not add documentation files unless the user or task explicitly asks for them (this file is an exception for agent guidance).
- Run the project’s linter and tests after substantive changes when those tools exist; fix new issues you introduce.

## When adding to this repo

As the codebase appears, update this section with:

- How to install dependencies and run the app locally.
- How to run tests and lint.
- Environment variables or secrets handling (never commit real secrets).
- Any architecture notes that help agents avoid breaking invariants.
