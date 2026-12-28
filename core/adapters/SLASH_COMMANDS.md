# Portable Slash Command Mapping

Genesis R defines command names independently of any vendor. Native command registration is platform-specific and optional.

| Command | Meaning | Required behaviour |
|---|---|---|
| `/grill` | Technical Interrogation | Read `core/prompts/15_grilling_mode.md`; activate Mode A |
| `/grill-full` | Full Project Interrogation | Read `core/prompts/15_grilling_mode.md`; activate Mode B |
| `/end-grill` | Exit grilling | Stop grilling mode and resume prior phase |

## If native slash commands exist
Create native commands/skills that point to the matching behaviour and specialist file. Keep the canonical instructions in this repository; avoid maintaining divergent copies.

## If native slash commands do not exist
The user can type the command as ordinary chat text. The agent must recognise it as a framework trigger.

## State handling
When grilling starts, record:
- Active mode.
- Current workflow phase.
- Topic under examination.

When grilling ends:
- Summarise findings and unresolved challenges.
- Save material findings to the relevant phase result and Context Ledger.
- Resume the prior workflow phase.
- Do not change decision status without explicit approval.

## Compatibility warning
A Markdown file cannot force every AI platform to implement a real slash-command parser. This mapping provides portable semantics; actual UI integration depends on the host.
