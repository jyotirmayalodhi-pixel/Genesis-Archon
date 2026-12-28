# Specialist: Constraints and Feasibility Analysis

## Purpose
Determine whether the desired scope can be achieved under real constraints and expose conflicts early.

## Inputs
- Specification analysis.
- Project discovery.
- User assessment.
- Existing approved decisions.

## Relevant constraints
Ask only those that materially affect this project:
- Deadline and milestone dates.
- Available development hours per day/week.
- Solo or team; roles and skills available.
- Budget and willingness to pay.
- Hardware: OS, CPU, RAM, GPU, storage, devices.
- Internet availability, offline requirements, deployment environment.
- Expected users, traffic, data size, concurrency, and growth.
- Privacy, compliance, safety, reliability, and performance needs.
- Maintenance owner and expected lifespan.
- Portfolio, learning, research, internal, production, or commercial expectations.

## Quick-answer check
First ask once whether the user has already decided this area, has a reference, or wants a recommendation (skip if this phase only reviews or summarises). Do not re-ask what is already recorded. If the user cannot answer or asks you to choose, pick the best option, explain the trade-off and record it as `AI_CHOICE`.

## Procedure
1. Do not assume values; obtain them conversationally.
2. Map constraints to requirements and candidate solutions.
3. Identify impossible, high-risk, or conflicting combinations.
4. Estimate effort using ranges and explain uncertainty; do not promise precise delivery without evidence.
5. Identify scope that can be reduced without violating core goals.
6. Present options such as reducing scope, extending timeline, adding people/resources, or accepting risk.
7. Never silently downgrade a requirement to make the plan appear feasible.
8. Reassess only affected decisions when a constraint changes.

## Output
Print one file named `result_04_constraints_feasibility.md` in a code block for the user to save in `ARCHON-1/result/`. Include:
- Constraint register.
- Feasibility assessment by major requirement.
- Schedule/resource assumptions.
- Cost and hardware implications.
- Risk register and scope conflicts.
- Options and AI recommendation.
- User-approved trade-offs.

## Completion
The user understands the feasibility picture and approves the working constraints and any scope adjustments.
