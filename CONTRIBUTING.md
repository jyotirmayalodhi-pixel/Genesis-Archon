# Contributing to Genesis Archon

> Contributions are by permission only. See `LICENSE`.

## Principles
1. Keep it modular: add focused prompts, do not grow the orchestrator with detail.
2. The orchestrator coordinates, specialists own their domain, the user approves material choices.
3. No silent overrides of shared rules or decisions.
4. Files must work as plain Markdown, given to an AI one at a time.
5. No unverifiable claims, fake links or invented pricing.
6. Free-first, not free-only.
7. Criticise ideas, never the person.

## Layout
- `ARCHON-1/START-HERE.md` is the only startup file for the interviewer.
- `ARCHON-1/README.md` is its file map and phase order.
- `ARCHON-2/START-HERE.md` is the only startup file for the prompt designer.
- Result files are the only thing passed from ARCHON-1 to ARCHON-2.
- `ARCHON-3/START-HERE.md` is the only startup file for the guide, which is read-only.

## Adding a specialist prompt
Define purpose, inputs, procedure, questions, output file name, approval gate and completion rule. Then add it to `ARCHON-1/README.md`, `ARCHON-1/core/00_MAIN.md` and the upload list in `ARCHON-2/README.md`.

## Before submitting
- Every path mentioned exists.
- Result file names match in both ARCHONs.
- Lite and Full mode phase lists match everywhere.
- No ARCHON writes code.
- Test with a small imaginary project.
