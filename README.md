# Learning modes for Codex and Claude Code

A practical engineering-learning system with two collaboration modes and an optional structured mentoring track.

## Modes

- **Learning Mode:** reason about concrete code, experiments, design choices and technical communication; teach before implementing when useful.
- **Working Mode:** deliver the requested work with concise explanations and verification.

The conversation keeps its selected mode until an explicit switch. Ordinary coding requests do not start a training curriculum.

## Deliberate technical mentorship

Start or resume a track when you want a mentor to determine what to learn next rather than simply assist with a task.

| Skill | Responsibility |
|---|---|
| `learning-planner` | Define direction, diagnose gaps through practical tasks, select existing material and prepare a ready challenge. |
| `technical-mentor` | Demonstrate reasoning, guide practice, fade support, assess transfer to fresh problems and feed evidence back into the plan. |

The cycle is direction → diagnostic → calibrated challenge → practice → transfer assessment → next challenge. No broad self-rating questionnaire, mandatory syllabus, new paid content or need to invent your own project.

The [competency map](skills/learning-planner/references/competencies.md) begins with software design (code comprehension, modelling, modularity, testing, refactoring and judgment), uses programming prerequisites when needed, and gradually introduces system design. Technologies and patterns are tools, not a checklist. AI collaboration and technical communication are cross-cutting skills.

A fresh problem is the test of transfer. Independent means owning the reasoning and validating the work, not avoiding every tool, note, or agent.

## Install or update

Requires Bash and standard Unix utilities. From the checkout:

```sh
bash install.sh --target both
```

Use `--target codex` or `--target claude` for one. The installer links the five skills and manages a startup block in `~/.codex/AGENTS.md` or `~/.claude/CLAUDE.md`, preserving other instructions. Existing conflicting skill destinations require `--force`, which backs them up. If migrating from an older setup, check for and remove any overlapping manual import of the old LearningSystem.md after verifying the new setup. Keep the checkout at a stable location.

Existing installations need to rerun the installer once to link the two new skills. Already-correct links are retained. Open a fresh conversation after updating.

## Use

| Action | Codex | Claude Code |
|---|---|---|
| Learning Mode | `$learn-mode` | `/learn-mode` |
| Working Mode | `$work-mode` | `/work-mode` |
| Start or resume a track | `$learning-planner` | `/learning-planner` |
| Run a coached challenge | `$technical-mentor` | `/technical-mentor` |

Example: "Help me build autonomy in software design in Java and gradually move toward system design. Prepare a practical diagnostic and guide me from there."

The planner prepares the exercise and chooses the next action; the mentor runs it. They use shared progress so you do not need to manually decide the next step.

## Personal materials and progress

The agent initializes private files under `~/.learning-modes/` as needed:

| File | Purpose |
|---|---|
| `sources.md` | Pointers to courses, boards, books, notes and repositories you already have. |
| `current.md` | Compact current goal, challenge, assessment and next action. |
| `progress.md` | Append-only evidence from meaningful learning milestones. |

Say "Add this Miro board to my study sources" or point the planner at an existing Markdown list. The planner selects only relevant resources and proposes free alternatives if necessary. It must not assume private resources can be accessed. Existing progress reflections are preserved.

Keep personal materials, progress and private links outside public repositories. The reusable blank templates and protocols live in the skill references. No installation of extra software or buying materials is required by the mentoring system.

## Customize

- Planning and competencies: `skills/learning-planner/`
- Coaching and progression: `skills/technical-mentor/`
- Ordinary modes and shared practices: `skills/learning-system/`

The symlinks allow updates to the underlying files to be read by both apps.
