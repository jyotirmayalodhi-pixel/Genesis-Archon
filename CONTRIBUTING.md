# Contributing to Genesis R

> Contributions are by permission only. See `LICENSE`.

Thanks for helping improve Genesis R. The framework is intended to remain portable, modular, transparent, and useful across AI environments.

## Contribution principles

1. **Keep it modular.** Add focused specialist prompts rather than growing the main file with every detail.
2. **Preserve authority boundaries.** The Main file orchestrates; specialists own their domain procedure; the user approves material choices.
3. **No silent overrides.** Changes to shared rules or decision semantics must be explicit and documented.
4. **Keep outputs separate.** Reusable instructions belong in `core/prompts/`; project-specific results belong in `results/<project-slug>/`.
5. **Be platform-neutral.** Core behaviour must work as plain Markdown. Platform-specific conveniences belong in `core/adapters/`.
6. **Be evidence-conscious.** Do not add unverifiable company/technology claims, fake links, or invented pricing.
7. **Free-first, not free-only.** Compare total value, limitations, licence, security, and operational cost.
8. **Respect the user.** Strong challenge is welcome; personal attacks are not.

## Adding a specialist prompt

A specialist prompt should define:
- Purpose and non-goals.
- Required inputs and files.
- Dependencies and decisions it may rely on.
- Procedure and adaptive question strategy.
- Research expectations.
- Trade-off and recommendation format.
- Output files and result location.
- Approval gates.
- Conflict handling.
- Completion criteria.

Update `core/00_MAIN.md` so the orchestrator knows when and how to invoke it. Update `README.md` if the public workflow or repository tree changes.

## Changing shared rules

If a proposed change affects user authority, approval status, research trust, free-first policy, project scope, or no-override behaviour:
- Explain the motivation.
- Identify affected specialist prompts and templates.
- Update all affected files consistently.
- Add a note to release notes or the pull request description.

## Testing a change

Before submitting:
- Check all referenced file paths exist.
- Check links and command names are consistent.
- Ensure a specialist cannot contradict shared operating rules.
- Ensure result templates can record status, rationale, sources, and revisions.
- Test the workflow with at least one small hypothetical new project.
- Verify the framework does not begin coding during blueprinting.

## Suggested pull request contents

Describe the problem, proposed change, files affected, compatibility impact, and an example of expected behaviour. Do not include private project data, secrets, tokens, or personal information.
