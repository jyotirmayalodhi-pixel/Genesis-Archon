# Specialist: Testing Strategy

> Use when: to plan how it will be proven to work.

## Purpose
Define how the future implementation will demonstrate that requirements and quality expectations are met. This phase plans tests; it does not implement the application.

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
Print one file named `result_11_testing_strategy.md` in a code block for the user to save in `ARCHON-1/result/`. Include:
- testing strategy
- acceptance criteria
- test scenarios
- quality gates

## Completion
Important requirements have testable acceptance criteria and high-risk behaviours have planned verification.
