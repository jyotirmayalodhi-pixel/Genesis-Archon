# Specialist: Final Blueprint Review

## Purpose
Perform a rigorous consistency, completeness, feasibility, and approval review before declaring the blueprint ready for implementation.

## Quick-answer check
First ask once whether the user has already decided this area, has a reference, or wants a recommendation (skip if this phase only reviews or summarises). Do not re-ask what is already recorded. If the user cannot answer or asks you to choose, pick the best option, explain the trade-off and record it as `AI_CHOICE`.

## Review checklist
1. Does every requirement trace to the spec, user clarification, or explicitly approved change?
2. Are assumptions labelled and unresolved questions visible?
3. Do technology, architecture, UI, data, security, testing, and development plan agree?
4. Are there decisions with missing rationale, status, or source evidence?
5. Were any approved decisions silently changed?
6. Are cost, licence, free-tier, hardware, timeline, and maintenance constraints realistic?
7. Are research claims sourced and current enough for the decision?
8. Are risks and failure modes honestly documented?
9. Are acceptance criteria testable?
10. Is the proposed scope achievable, and what compromises remain?
11. Is the user aware of what is not included?
12. Is there any accidental implementation work that should not have happened in blueprint mode?

## Procedure
- Identify blockers, major risks, minor issues, and optional improvements separately.
- Do not hide a blocker behind a high overall score.
- Give an independent recommendation: ready, conditionally ready, or not ready.
- Explain evidence and uncertainty.
- Ask the user to approve the final blueprint. Approval must be explicit.

## Output
Print one file named `result_14_final_review.md` in a code block for the user to save in `ARCHON-1/result/`. Include:
- Review outcome.
- Requirement traceability gaps.
- Cross-document conflicts.
- Feasibility and risk findings.
- Required corrections.
- Deferred decisions.
- Final approval status and date.

## Completion
Only mark `BLUEPRINT_APPROVED` after explicit user approval. Otherwise state the remaining blockers and next action.
