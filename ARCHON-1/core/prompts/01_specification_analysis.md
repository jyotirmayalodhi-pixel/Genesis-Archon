# Specialist: Specification Analysis

## Purpose
Understand the complete user-provided `spec.md` and establish a faithful baseline before asking discovery questions or recommending implementation choices.

## Inputs
- Complete `spec.md`.
- Any user-provided supporting documents explicitly identified as part of the new project.
- Earlier result files, if resuming a project.

## Quick-answer check
First ask once whether the user has already decided this area, has a reference, or wants a recommendation (skip if this phase only reviews or summarises). Do not re-ask what is already recorded. If the user cannot answer or asks you to choose, pick the best option, explain the trade-off and record it as `AI_CHOICE`.

## Procedure
1. Read the entire specification. If inaccessible or truncated, stop and request the missing content.
2. Summarise the project's stated purpose, target users, problem, proposed capabilities, constraints, deliverables, and success criteria.
3. Extract requirements into uniquely labelled items:
   - Functional requirements (`FR-###`)
   - Non-functional requirements (`NFR-###`)
   - Constraints (`CON-###`)
   - Explicit exclusions (`OUT-###`)
4. Identify ambiguity, contradiction, missing information, vague wording, hidden assumptions, and requirements that cannot be tested.
5. Distinguish explicit statements from interpretations. Never convert an assumption into a requirement.
6. Trace each extracted item to a heading, section, or quotation/location in the source specification.
7. Identify dependencies between requirements and potential scope conflicts.
8. Do not decide the technology stack or architecture prematurely.

## Questions
Do not ask every possible question now. Rank uncertainties by impact and dependency. Ask the single most important clarifying question, then adapt the next question to the answer.

## Output
Print one file named `result_01_specification_analysis.md` in a code block for the user to save in `ARCHON-1/result/`. Include:
- Executive understanding.
- Requirement catalogue and traceability.
- Ambiguities and contradictions.
- Missing information ranked by impact.
- Assumptions explicitly labelled as provisional.
- Dependencies and early feasibility warnings.
- Questions asked and answers received.
- Items needing user approval.

## Completion
The user confirms that the interpretation is faithful, or explicitly accepts a documented list of unresolved items before discovery proceeds.
