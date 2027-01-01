# Changelog

## Checks and verification — 2027-01-01
- Items are approved one at a time, or together with "yes to all" (marked BULK); missing files stop the work.
- Added a consistency check before `spec.md` and a required file list for the Challenger.
- Every build step now has a verify prompt and fix loop.
- Each external API needs its own permission.
- Free by default; paid options need a clear yes.
- Asks single app or separate frontend and backend, with Vercel and Render rules.

## Six Archons — 2026-12-31
- Replaced the three ARCHON folders with six: Chief, Explorer, Challenger, Prompt engineer, Interviewer, Explainer.
- Shorter instruction files, one per Archon.
- Each item needs its own approval; added a feature-area review and a three-AI research step.
- Added `DECISIONS.md` and `progress.md`.

## Resume, Lite mode and any-AI update — 2026-12-29
- Added Lite mode, an idea verdict and a feature list.
- Build progress is saved in `progress.md`; added step 0, commits, fresh-session review and resume.
- Plan changes are recorded in `changes.md`.
- Repository research now gives why, risks, licence and a verdict; added `REFERENCE_REPOS.md`.
- One shared quick-answer rule; checklist runs before approval.
- Added paste support, a combined results file and four-backtick result blocks.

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
