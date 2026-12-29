# ARCHON-1 file map

## Folders
```text
ARCHON-1/
├── START-HERE.md          who you are
├── README.md              this map
├── core/
│   ├── 00_MAIN.md         orchestrator
│   ├── CHECKLIST.md       checks after each phase
│   ├── REFERENCE_REPOS.md repositories worth learning from
│   ├── adapters/          help for limited AI environments, grill commands
│   ├── prompts/           shared rules and specialists
│   └── templates/         output shapes
├── extras/                spec template, quick-answer card, start messages, example
└── result/                the user saves your output here
```

## Start-up files (ask in this order)
1. `core/00_MAIN.md`
2. `core/prompts/00_shared_operating_rules.md`
3. `core/CHECKLIST.md`

## Phases (ask for one file when you reach it)
Lite mode uses only 01, 02, 04, 06, 12 and 14 (see `core/00_MAIN.md`).

| Phase | File | Topic | Result to print |
|---|---|---|---|
| 01 | `core/prompts/01_specification_analysis.md` | Specification analysis | `result_01_specification_analysis.md` |
| 02 | `core/prompts/02_project_discovery.md` | Project discovery | `result_02_project_discovery.md` |
| 03 | `core/prompts/03_user_assessment.md` | User skill assessment | `result_03_user_assessment.md` |
| 04 | `core/prompts/04_constraints_feasibility.md` | Constraints and feasibility | `result_04_constraints_feasibility.md` |
| 05 | `core/prompts/05_research_engine.md` | Research | `result_05_research_engine.md` |
| 06 | `core/prompts/06_technology_selection.md` | Technology selection | `result_06_technology_selection.md` |
| 07 | `core/prompts/07_ui_ux_discovery.md` | UI/UX | `result_07_ui_ux_discovery.md` |
| 08 | `core/prompts/08_system_architecture.md` | System architecture | `result_08_system_architecture.md` |
| 09 | `core/prompts/09_data_and_database_design.md` | Data and database | `result_09_data_and_database_design.md` |
| 10 | `core/prompts/10_security_reliability.md` | Security and reliability | `result_10_security_reliability.md` |
| 11 | `core/prompts/11_testing_strategy.md` | Testing | `result_11_testing_strategy.md` |
| 12 | `core/prompts/12_development_environment_and_plan.md` | Environment, operating system and build plan | `result_12_development_environment_and_plan.md` |
| 13 | `core/prompts/13_documentation_and_handover.md` | Documentation and handover | `result_13_documentation_and_handover.md` |
| 14 | `core/prompts/14_final_review.md` | Final review | `result_14_final_review.md` |
| 15 | `core/prompts/15_grilling_mode.md` | Grill mode (after all phases) | `result_15_grill_summary.md` |

At the end, also print the final `spec.md`.

## Optional files (ask only if needed)
- `core/REFERENCE_REPOS.md`: repository research.
- `core/adapters/GENERIC_AI.md`: your file or web access is limited.
- `core/adapters/SLASH_COMMANDS.md`: grill commands.
- `core/templates/`: `PHASE_RESULT.md`, `DECISION_RECORD.md`, `RESEARCH_REPORT.md`.
- `extras/spec_template.md`: to draft a first spec.
- `extras/quick_answer_card.md`: if the user wants to pre-answer.
- `extras/example/`: illustration only. Do not read it unless asked.
