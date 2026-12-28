# Generic AI Environment Adapter

Use this adapter when running Genesis R in an AI assistant or coding agent that can read Markdown files.

## Startup instruction
The user should provide this repository (and `spec.md` if they have one), then instruct the agent:

> Read `README.md` and follow it in order. Do not start coding. Store all project-specific findings under `results/<project-slug>/`.

## File access
- Confirm which files are accessible.
- Use exact relative paths.
- If the agent cannot access a file, request upload/paste.
- Never pretend that inaccessible files were read.
- Keep reusable framework files and project outputs separate.

## Research access
If web/GitHub access is unavailable, disclose that limitation. Ask the user to provide sources or proceed with clearly labelled non-current background knowledge. Never fabricate research.

## File writing
If file editing is supported, create/update result files. Otherwise provide full Markdown contents and intended paths for the user to save.

## Context limits
When context is limited, use `PROJECT_INDEX.md` and `PROJECT_CONTEXT_LEDGER.md` as the continuity anchors. Read the latest phase result and relevant specialist prompt before continuing. Do not rely on hidden chat history as the only record.
