# Genesis Archon: start here

Genesis Archon helps you plan a project with AI before any code is written. Your coding tool (Antigravity, Cursor, Claude Code or another) does the coding.

| Folder | What it does | When to use it |
|---|---|---|
| `ARCHON-1` | Interviews you and builds the plan | First |
| `ARCHON-2` | Writes prompts for your coding tool | After the plan is finished |
| `ARCHON-3` | Answers your doubts about the project | Any time |

Works with any chat AI. Unzip the project first. Give the AI the `.md` files, not a zip. No upload button? Paste the text with the file name on top.

Small project? ARCHON-1 offers **Lite** mode (6 phases instead of 14). Use a new chat for each ARCHON.

## Step 1: Plan with ARCHON-1
1. In the first message, upload **both** `ARCHON-1/START-HERE.md` and `ARCHON-1/README.md`. Write: "Read these and follow them."
2. The AI asks for one file at a time. Upload the file it names.
3. Answer its questions. Not sure? Say "you choose".
4. When a phase ends, it gives you a result file. Download or copy it into `ARCHON-1/result/` with the same name.
5. It asks if you saved it and if you want to add anything. Say "done" to move on.
6. At the end it can grill you, then it gives you `spec.md`. Save it in the same folder.

## Step 2: Build with ARCHON-2
1. In a new chat, upload **both** `ARCHON-2/START-HERE.md` and `ARCHON-2/README.md`.
2. Upload the files it asks for, then **all** files from `ARCHON-1/result/` together.
3. It gives one prompt at a time, with a file name. Save it in `ARCHON-2/prompts/`.
4. Paste the prompt into your coding tool. Paste the tool's report back to get the next one.
5. Save the latest `progress.md` in `ARCHON-2/prompts/` and in your project folder.

## Step 3: Ask ARCHON-3 when you have doubts
1. In a new chat, upload **both** `ARCHON-3/START-HERE.md` and `ARCHON-3/README.md`.
2. Pick a mode: **interview** (it questions you, so you learn to explain your project) or **normal** (it explains things to you).
3. Upload your result files, `spec.md` and saved prompts.

## If a chat is lost
Open a new chat, give the START-HERE and README of that ARCHON, then your saved files (for building, include `progress.md`). It continues from where you stopped.

Never put passwords, API keys or tokens in any file. See `LICENSE` for terms of use.
