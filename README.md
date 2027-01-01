# Genesis Archon

Plan a project with six AI helpers ("Archons"), then build it with Antigravity.
**You sit in the middle.** You carry answers between AIs, and you make every decision.

| Archon | Job | Use this AI | File |
|---|---|---|---|
| 1 Chief | Says what happens next, records decisions | Gemini | `ARCHON 1/CHIEF.md` |
| 2 Explorer | Understands and researches the idea | Gemini + Perplexity, DeepSeek, ChatGPT | `ARCHON 2/EXPLORER.md` |
| 3 Challenger | Tests your choices | Claude | `ARCHON 3/CHALLENGER.md` |
| 4 Prompt engineer | Writes build prompts | Gemini | `ARCHON 4/PROMPT_ENGINEER.md` |
| 5 Interviewer | Quizzes you on your project | ChatGPT (or Claude) | `ARCHON 5/INTERVIEWER.md` |
| 6 Explainer | Explains things simply | Gemini | `ARCHON 6/EXPLAINER.md` |

## Cost
Everything is free by default. The AI asks before anything paid.

## How to start
1. Unzip this folder.
2. Open a new Gemini chat. Upload `ARCHON 1/CHIEF.md`, `DECISIONS.md` and `progress.md`.
3. Type: **Follow CHIEF.md.**
4. The Chief tells you which Archon to use next and what to give it.

## Hosting choice
The Chief asks whether you want one single app or a separate frontend (Vercel) and backend (Render).

## The order
1. **Idea** - Chief, then Explorer, Challenger, back to Chief.
2. **Technology** - same loop.
3. **UI/UX, system design, database, security** - Challenger, one topic at a time. Unsure about a topic? Ask the Explainer first.
4. **GitHub search** - one round with the Explorer, after the design is settled.
5. **Build** - For each step: build prompt, verify prompt in a new Antigravity session, fix any bugs, verify again, then the next step.
6. **Check yourself** - Interviewer, any time something is built or designed.

The full three-AI research loop is for big questions (idea, technology). For small ones, one AI is enough.

## Saving answers
Save each answer in that Archon's `results/` folder as `topic_source.md`, for example `idea_perplexity.md`, `idea_summary.md`, `tech_challenge.md`.

## The two shared files
- **DECISIONS.md** - only what you approved. The Chief writes the line, you paste it in.
- **progress.md** - your bookmark. Paste the Chief's update. While building, Antigravity updates it.

## Lost a chat?
Open a new one and upload that Archon's file, `DECISIONS.md`, `progress.md` and the results for the current topic.

**Never paste passwords, API keys or `.env` files into any AI.**
