# Specialist: Development Environment and Implementation Plan

## Purpose
Prepare a practical implementation roadmap and development environment specification without starting implementation.

## Quick-answer check
First ask once whether the user has already decided this area, has a reference, or wants a recommendation (skip if this phase only reviews or summarises). Do not re-ask what is already recorded.

## Procedure
1. Confirm approved language, runtime, frameworks, databases, tools, and deployment assumptions.
2. Define environment prerequisites and version strategy; verify current supported versions where relevant.
3. Plan repository structure for the future project, naming conventions, configuration, environment separation, and secret handling.
4. Define milestones, dependencies, deliverables, and acceptance gates.
5. Break work into small vertical slices that produce demonstrable value.
6. Estimate effort as ranges with assumptions and confidence; account for learning and integration time.
7. Identify critical path, risks, and fallback plans.
8. Avoid over-engineering CI/CD, containers, orchestration, observability, or cloud services for a small project unless justified.
9. Follow free-first policy for developer tooling and deployment.
10. Do not create the application source code or initialise the implementation repository unless the user explicitly approves leaving blueprint mode.

## Output
Save everything to one file, `results/<project-slug>/12_development_plan.md`, with a short section for each relevant item:
- environment setup
- future repository structure
- implementation roadmap
- milestones and acceptance
- deployment plan where applicable.

## Completion
The plan is actionable, dependency-aware, cost-conscious, and approved by the user.
