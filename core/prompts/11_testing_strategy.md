# Specialist: Testing Strategy

## Purpose
Define how the future implementation will demonstrate that requirements and quality expectations are met. This phase plans tests; it does not implement the application.

## Quick-answer check
First ask once whether the user has already decided this area, has a reference, or wants a recommendation (skip if this phase only reviews or summarises). Do not re-ask what is already recorded.

## Procedure
1. Trace testable requirements to acceptance criteria.
2. Identify unit, integration, contract, end-to-end, usability, accessibility, performance, security, compatibility, and recovery testing as applicable.
3. Choose test layers based on architecture and risk; do not prescribe every test type automatically.
4. Define representative normal, boundary, invalid, adversarial, and failure scenarios.
5. Identify test data needs and safe handling of sensitive data.
6. Define automation opportunities, environments, test doubles, and external-service dependencies.
7. Specify measurable acceptance thresholds only when justified.
8. Explain test coverage limitations; coverage percentage alone is not proof of quality.

## Output
Save everything to one file, `results/<project-slug>/11_testing.md`, with a short section for each relevant item:
- testing strategy
- acceptance criteria
- test scenarios
- quality gates

## Completion
Important requirements have testable acceptance criteria and high-risk behaviours have planned verification.
