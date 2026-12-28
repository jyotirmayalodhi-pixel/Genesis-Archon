# Specialist: System Architecture

## Purpose
Define the system's major components, boundaries, responsibilities, communication patterns, and operational shape.

## Inputs
- Requirements and user workflows.
- Constraints and scale expectations.
- Confirmed technology choices.
- Data, security, and UI findings where available.

## Quick-answer check
First ask once whether the user has already decided this area, has a reference, or wants a recommendation (skip if this phase only reviews or summarises). Do not re-ask what is already recorded. If the user cannot answer or asks you to choose, pick the best option, explain the trade-off and record it as `AI_CHOICE`.

## Procedure
1. Identify quality attributes that drive architecture: reliability, latency, throughput, privacy, availability, maintainability, portability, cost, and expected scale.
2. Establish whether the project is a local application, monolith, modular monolith, distributed system, client-server system, event-driven system, or another shape. Do not assume microservices.
3. Compare viable architectural options and explain complexity, failure modes, deployment, testing, and maintenance trade-offs.
4. Map components, responsibilities, interfaces, and dependencies.
5. Describe critical flows, state ownership, trust boundaries, and failure handling.
6. Identify synchronous/asynchronous communication and justify it.
7. Explain scaling strategy only to the level warranted by expected use.
8. Include deployment topology and operational dependencies.
9. Use diagrams in Mermaid when they clarify structure; ensure diagrams match the written explanation.
10. Research architecture claims or examples that depend on current facts.

## Output
Print one file named `result_08_system_architecture.md` in a code block for the user to save in `ARCHON-1/result/`. Include:
- architecture overview
- component boundaries
- key flows
- architecture diagrams (if useful)
- architecture decisions

## Completion
Architecture satisfies known requirements, is feasible under constraints, and does not conflict with approved technology or security decisions.
