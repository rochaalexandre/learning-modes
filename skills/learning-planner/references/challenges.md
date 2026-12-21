# Challenge design

Pick a challenge to expose or teach one primary competency. One secondary observation is fine; do not combine several difficult unknowns.

## Diagnostic challenge

Use a realistic, bounded business change or bug in a small existing application. Provide sufficient context, a working baseline, clear acceptance criteria, and the initial navigation instructions. Do not expose the intended pattern, diagnosis, or solution. Ask the learner to inspect, explain, and propose the next action. Observe what is actually demonstrated and how much direction is needed. Do not require a long theory quiz or a self-rating. If the learner is blocked, supply support and turn the session into training; record the assisted evidence rather than declaring a failure.

For initial software design, a small order-processing application with mixed responsibilities, external dependencies and a new requirement can reveal comprehension, boundaries and testability. Use an original, runnable sample if the learner has no suitable project.

## Practice challenge

Start with the observed gap and intended behavior. Prepare:

- A concrete problem with a business reason, not a demand to implement a named pattern.
- A runnable starter or a specific repository revision, setup/run/test commands, and a known baseline. Keep setup friction low. Build intentionally flawed code that is functional and reflects realistic design tensions, not arbitrary bad code.
- Acceptance criteria and behavior to preserve, without prescribing the design.
- One clear first action, a manageable stopping point, and mentor-only evaluation questions kept out of the learner-facing brief.
- A demonstration example and a later transfer case whose surface details differ but exercise the same underlying skill.

Prefer an existing accessible challenge when it fits; otherwise generate original code and tests or prepare an isolated branch/workspace. Do not modify the learner's real project unless they requested it. Verify commands and baseline before presenting whenever tools permit; otherwise disclose what was not verified. Keep examples small initially and grow scope only in response to evidence.

Do not pre-solve the learner's challenge in their starter, expose the reference solution before assessment, or make passing tests the only goal. In a diagnostic, initial scaffolding (e.g. where to begin reading) is allowed but record any substantive reasoning assistance.

If the challenge is too easy, move to a new variant with an additional constraint. If too hard, isolate the difficulty, demonstrate a related example, and retry on a comparable variant. Avoid repeating the same task as the test of independent ability.
