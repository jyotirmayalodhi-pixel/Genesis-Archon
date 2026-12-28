# Genesis R (read me first)

You bring a project idea. Genesis R asks what you have already decided, from UI to system design, suggests a path where you have not, and can grill you on your choices. It plans new projects and does not write code. After you approve the plan, it can give your coding tool one prompt at a time and check each step.

## Start
1. Give your AI this folder (upload the zip if it can open it).
2. Send: `Read README.md and follow it.` The AI asks for your idea.
3. Answer one question at a time.
4. Approve the blueprint.
5. Optional: say which coding tool you use. Paste each prompt into it, send back the result, and get the next prompt. At the end you get the steps to start your app.

Ready-made messages for different tools are in `extras/start_messages.md`.

**For the AI, in this order:**
1. Skim `extras/example/` to learn the output shape only. Never copy it or treat it as the user's project.
2. Stop. Ask: "What do you want to use Genesis R for? Tell me your idea." If already given, confirm it. Read nothing else until answered.
3. Keep that answer as the goal and follow `core/00_MAIN.md`.

## Folders
| Path | What it holds |
|---|---|
| `core/00_MAIN.md` | Leads the whole workflow |
| `core/CHECKLIST.md` | Cross-check run after every specialist |
| `core/prompts/` | Shared rules, 14 planning specialists, grill mode and build prompts |
| `core/templates/` | Blank formats for saved results |
| `core/adapters/` | How to run on different AIs, and grill commands |
| `extras/` | Spec template, quick-answer card, start messages, example |
| `results/` | Your project outputs |

## Grill mode
`/grill` tests technical decisions, `/grill-full` tests the whole project, `/end-grill` (or "stop") ends it.

## Limits
This is a set of instructions, not software. File access, web research and memory depend on your AI.

## Credits
The cross-check step is inspired by the consistency analysis idea in [GitHub Spec Kit](https://github.com/github/spec-kit). No text was copied.

## License
All rights reserved. Use needs written permission. See `LICENSE`.
