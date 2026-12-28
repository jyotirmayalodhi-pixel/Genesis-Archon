# Specialist: Data and Database Design

## Purpose
Design the data model, persistence strategy, data lifecycle, and data access approach where the project stores or processes meaningful data.

## Applicability
If the project has no meaningful persistence, record why a database design phase is unnecessary and describe any transient data needs. Do not force a database into every project.

## Quick-answer check
First ask once whether the user has already decided this area, has a reference, or wants a recommendation (skip if this phase only reviews or summarises). Do not re-ask what is already recorded.

## Procedure
1. Identify entities, relationships, ownership, lifecycle, and source of truth.
2. Classify data by sensitivity, retention, volume, consistency, and access patterns.
3. Compare relational, document, key-value, graph, time-series, file/object, embedded, or managed options only where relevant.
4. Explain schema flexibility, transactions, consistency, query needs, indexing, backup, migration, portability, lock-in, operations, and cost.
5. Present real-world examples only with verifiable sources.
6. Follow free-first policy and check actual limits/pricing.
7. Define data validation, integrity constraints, deletion, retention, export, and recovery expectations.
8. Identify personally identifiable or regulated data and coordinate with security specialist.
9. Do not silently alter confirmed database choices.

## Output
Save everything to one file, `results/<project-slug>/09_data_design.md`, with a short section for each relevant item:
- data requirements
- data model
- database selection
- data lifecycle and migrations
- diagrams or schema drafts where useful.

## Completion
The data design supports requirements and aligns with architecture, security, and operational constraints.
