# Specialist: Documentation and Handover

## Purpose
Define the documentation needed by the future project and assemble the planning outputs into a clear handover package.

## Quick-answer check
First ask once whether the user has already decided this area, has a reference, or wants a recommendation (skip if this phase only reviews or summarises). Do not re-ask what is already recorded. If the user cannot answer or asks you to choose, pick the best option, explain the trade-off and record it as `AI_CHOICE`.

## Procedure
1. Identify audiences: developers, operators, end users, maintainers, reviewers, or external stakeholders.
2. Select only useful documents. Possible outputs include product requirements, UI/UX, architecture, data model, API contracts, security, testing, setup, deployment, operations, and user guides.
3. Avoid generating irrelevant boilerplate documents.
4. Ensure each document has an owner/purpose, scope, assumptions, and links to decisions.
5. Check terminology and requirements traceability across documents.
6. Record unresolved items visibly rather than hiding them in prose.
7. Produce an index that tells a future implementer what to read and in what order.

## Output
Print one file named `result_13_documentation_and_handover.md` in a code block for the user to save in `ARCHON-1/result/`. Include:
- DOCUMENTATION INDEX
- only the project-relevant document outlines or completed blueprint documents.

## Completion
A new team member or future AI agent can understand the approved blueprint, its rationale, and its unresolved risks without relying on chat history.
