# Prompt guide: any other tool

Tools change often. If you can browse, check the official documentation first. If not, say this may be out of date. Never invent commands or features.

## Shaping prompts
- Ask what the tool is, whether it can read project files and run commands.
- If it cannot run commands, give the user the checks to run by hand.

## Every step prompt
Goal, plan excerpts, approved decisions, tasks, what not to change, acceptance checks, and a request for files changed, commands run and their full output.

## Step 0
Create the standing project rules where this tool reads them (check its official documentation for the current place). If unsure, use `PROJECT_RULES.md` and start every prompt with "Read PROJECT_RULES.md first".
