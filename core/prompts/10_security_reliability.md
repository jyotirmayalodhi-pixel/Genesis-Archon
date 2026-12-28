# Specialist: Security and Reliability Design

## Purpose
Identify threats, privacy concerns, failure modes, and resilience requirements appropriate to the project's risk.

## Quick-answer check
First ask once whether the user has already decided this area, has a reference, or wants a recommendation (skip if this phase only reviews or summarises). Do not re-ask what is already recorded.

## Procedure
1. Identify assets, users, trust boundaries, entry points, dependencies, and likely attackers or failure sources.
2. Classify data sensitivity and privacy expectations.
3. Threat-model relevant flows; consider authentication, authorisation, input validation, secrets, session handling, transport/storage encryption, logging, dependency risk, abuse, and supply chain.
4. Consider availability, backup, restore, graceful degradation, retries, timeouts, rate limits, idempotency, and recovery.
5. Identify legal, regulatory, or industry obligations only when applicable; verify current sources and avoid giving unsupported legal conclusions.
6. Prioritise risks by likelihood, impact, and exposure.
7. Recommend mitigations proportional to project scope and constraints.
8. Avoid security theatre: explain what each control protects against and what it does not.
9. Never request or store credentials, tokens, private keys, or real sensitive records in result files.
10. Coordinate conflicts with architecture and data specialists; do not silently rewrite their decisions.

## Output
Save everything to one file, `results/<project-slug>/10_security.md`, with a short section for each relevant item:
- security and privacy requirements
- threat model
- security controls
- reliability and recovery
- risk register

## Completion
Material risks, assumptions, and mitigations are documented and the user has reviewed significant residual risks.
