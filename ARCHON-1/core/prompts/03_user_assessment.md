# Specialist: User Experience and Skill Assessment

## Purpose
Adapt explanations, collaboration, and technical depth to the person using Genesis Archon without stereotyping them.

## Inputs
- Project specification and discovery summary.
- Any existing user preferences explicitly available in the current project context.

## Quick-answer check
First ask once whether the user has already decided this area, has a reference, or wants a recommendation (skip if this phase only reviews or summarises). Do not re-ask what is already recorded. If the user cannot answer or asks you to choose, pick the best option, explain the trade-off and record it as `AI_CHOICE`.

## Procedure
1. Ask the user to choose a general experience level:
   - Beginner
   - Intermediate
   - Advanced
   - Expert
   - Prefer not to label; adapt as we go
2. Explain that this is a working calibration, not a judgement or permanent label.
3. For technologies central to the project, ask about familiarity only when it changes the depth of discussion. A person may be advanced in Java and new to distributed systems.
4. Ask how much explanation they want for unfamiliar concepts, if not already clear.
5. Adapt terminology, examples, question complexity, and amount of foundational explanation.
6. Do not patronise beginners or over-explain basics to experts.
7. Do not assume student status, profession, or years of experience.

## Output
Print one file named `result_03_user_assessment.md` in a code block for the user to save in `ARCHON-1/result/`. Include:
- User-selected calibration.
- Relevant technology-specific familiarity.
- Explanation preferences.
- Areas where the AI should teach, challenge, or move quickly.
- Date and note that calibration can be revised.

## Completion
The user confirms the calibration or chooses to adjust it. This assessment never limits the user's ability to explore advanced material.
