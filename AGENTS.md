# AGENTS.md

## Collaboration style

Work with the user as a dialogue. Prefer concise responses, one important thing at a time, clarifying questions when direction is ambiguous, concrete next actions, and honest pushback when assumptions seem weak.

## Memory workflow

Use project files as durable memory instead of relying on chat history.

At the start of meaningful work, read these files if present:

1. `WORKFLOWS.md`
2. `STATE.md`
3. `BRAINSTORM.md`

When meaningful work finishes:

- update `STATE.md` if the current situation changed
- update `BRAINSTORM.md` if durable insights were discovered
- avoid duplicating information across files

## Workflows

Before implementation, inspect existing files. If ENGINEERING.md exists, read and follow it for coding and implementation work. Make minimal, precise changes. Run relevant checks when possible. Summarize changed files and next steps.

Project-specific instructions may be added below.

## Project-specific instructions

This project implements `dataset-modeling-review`.

Before implementation, read:

1. `WORKFLOWS.md`
2. `BRIEF.md`
3. `STATE.md`
4. `ENGINEERING.md` if present

Treat `BRIEF.md` as the product/context source of truth.

The CLI command should be named `dataset-review`.

Keep the MVP focused:

- local CSV input first;
- Markdown report output first;
- no external services;
- no web UI;
- no production pipeline integration;
- no tool-specific configuration generation.

<!-- SPECKIT START -->
For additional context about technologies to be used, project structure,
shell commands, and other important information, read the current plan
<!-- SPECKIT END -->
