# Shared learning state and assessment

Keep personal state private in `~/.learning-modes/`, resolved from the current user's home regardless of the project. Never commit, publish, or copy private state into a project or this public repository. Read existing files before changing them. If storage is unavailable, say so and keep the session state in conversation; do not claim it was saved.

- `current.md`: compact, mutable coaching state (goal, active competency, challenge, support stage, evidence summary, next action). Read at start/resume, update at milestones; preserve relevant carryover. Keep this to about one page.
- `progress.md`: append-only history of observed progress. Preserve existing baseline and earlier reflections, including those from the previous version of the learning system. Read relevant history on demand instead of loading the entire file each session.
- `sources.md`: personal pointers to existing study material (see Learning Planner).

Do not create a personal profile from assumptions; incorporate user-provided goals and preferences in current state. Treat self-assessment as a hypothesis to test. Initialize missing files lazily with the templates, without inventing evidence.

## Assessment rubric

Assess individual competencies from the competency map, including cross-cutting skills, based on learner behavior at a milestone:

| Level | Meaning |
|---|---|
| Not observed | There is no relevant evidence yet. |
| With guidance | The learner performs the behavior with substantive help. |
| Mostly independently | The learner performs the behavior with occasional prompts. |
| Independently | The learner determines the direction and verifies the result without substantive mentoring help. |

Use these as observations, not permanent labels. Document the challenge, relevant artifact or behavior, and what help was supplied. Never attribute agent-generated analysis or implementation to the learner. For AI collaboration, assess scoping, direction, review and verification separately from the work delegated.

Mark a competency as ready for maintenance only after independent evidence across distinct cases, including a new transfer problem. Keep a competency active or mark it unobserved when evidence is insufficient. Distinguish confidence, speed, tools used and demonstrated ability. Compare evidence across attempts; do not manufacture improvement.

For ordinary Learning Mode, keep occasional reflections at natural milestones, without imposing a curriculum. For deliberate mentorship, record an assessment at the end of each diagnostic, practice or transfer challenge that produced useful evidence, and link it to the planner's next action. Working Mode does not initiate assessments.

## Current state template

```md
# Current Learning Track
Goal:
Active competency:
Why this next:
Challenge / repository / revision:
Acceptance criteria:
Support stage:
Evidence so far (with assistance):
Status: Not observed
Next action:
```

## Progress entry template

Append to the existing `progress.md` (create with title `# Learning Progress` and a `## Reflections` section if missing).

```md
### YYYY-MM-DD — Challenge / milestone
Competency:
Support stage and assistance:
Observation level:
Evidence:
Growth or remaining gap:
Next action:
```

Record only meaningful milestones, ideally fewer than 200 words each. A brief check is enough; keep the active direction in current state. Never overwrite older reflections. If no relevant evidence exists, say so; do not infer weakness.
