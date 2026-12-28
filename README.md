# Genesis Archon: how to use this project

Genesis Archon uses two AI chats to plan a new project. Neither one writes code. Only your coding tool (Antigravity, Cursor, Claude Code or another) does.

| Folder | Who it is | What you get |
|---|---|---|
| `ARCHON-1/` | The interviewer | Result files, including your final `spec.md` |
| `ARCHON-2/` | The prompt designer | Build prompts, written in the chat |

## Before you start
Unzip the folder on your computer. Many chat AIs (including Gemini chat at times) cannot open a zip, so you give them the `.md` files one at a time.

## Part 1: ARCHON-1
1. Open a new chat. Upload or paste `ARCHON-1/START-HERE.md` and send: "Read this and follow it."
2. It asks for `ARCHON-1/README.md`, then for the other files one at a time. Give it each file it names.
3. Answer its questions. If you cannot answer, say "you choose" and it picks the best option.
4. At the end of each phase it prints a result file. Save it in `ARCHON-1/result/` with the exact name it gives.
5. After all phases it asks whether you want grill mode. Type `/end-grill` to leave it.
6. It prints your final `spec.md` and a handoff message for the next chat.

## Part 2: ARCHON-2
1. Open a new chat. Upload or paste `ARCHON-2/START-HERE.md` with the handoff message.
2. It asks for `ARCHON-2/README.md` and one core file, plus the guide for your coding tool.
3. Upload all files from `ARCHON-1/result/` at the same time.
4. Copy each prompt from the chat into your coding tool. Paste the tool's report back to get the next one.

## If a chat gets too long or is lost
Start a new chat, give it `START-HERE.md`, then upload the result files you already saved. It continues from the next missing phase.

## Never put secrets in any file
No passwords, API keys or tokens.

## License
All rights reserved. See `LICENSE`.
