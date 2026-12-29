# Prompt guide: Claude Code

Tools change often. If you can browse, check the official documentation first. If not, say this may be out of date. Never invent commands or features.

## Shaping prompts
- A coding agent that runs in the terminal and other surfaces.
- In step 0, create a `CLAUDE.md` holding the standing project rules.
- Ask it to run the acceptance checks and show the output.

## Every step prompt
Goal, plan excerpts, approved decisions, tasks, what not to change, acceptance checks, and a request for files changed, commands run and their full output.

## Step 0
Create the standing project rules where this tool reads them (check its official documentation for the current place). If unsure, use `PROJECT_RULES.md` and start every prompt with "Read PROJECT_RULES.md first".
