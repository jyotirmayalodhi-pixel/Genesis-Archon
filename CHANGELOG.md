# Changelog

## ARCHON-3 and startup update — 2026-12-29
- Added `ARCHON-3`, a project guide with interview and normal modes.
- START-HERE and README are now uploaded together.
- ARCHON-1 confirms each result is saved and complete before moving on.
- ARCHON-2 prompts are saved by the user in `ARCHON-2/prompts/`.

## Two-ARCHON structure — 2026-12-29
- Split into `ARCHON-1` (interviewer) and `ARCHON-2` (prompt designer).
- Files are now given to the AI one at a time; no zip access needed.
- Each phase prints a `result_<phase>.md` for the user to save. Added a final `spec.md`.
- Context Ledger and Project Index replaced by a Decisions table and Carry-forward notes in each result file.
- Grill mode is offered after all phases.
- Build prompts moved to `ARCHON-2`, with one guide per coding tool.

## Revised repository — 2026-12-29

### Startup and instruction architecture
- Added `START-HERE.md` as the single AI entrypoint.
- Repositioned `README.md` as informational documentation.
- Updated generic adapter and startup messages to point to `START-HERE.md`.
- Defined instruction precedence and explicit conflict escalation.
- Added staged context loading to avoid reading every specialist and example at startup.

### Reliability and anti-hallucination
- Added file-state distinctions: found, read, referenced, missing, inaccessible, and not yet needed.
- Added source verification, assumption labelling, and unverified-check rules.
- Clarified that examples, templates, and external content cannot create project requirements.
- Strengthened context recovery and specialist handoff guidance.

### Maintenance
- Updated the contribution guidance, cross-check checklist, results guidance, and example README.
- Preserved the existing specialist prompts, templates, example content, and license unless explicitly noted above.
