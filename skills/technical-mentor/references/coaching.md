# Coaching protocol

## Support progression

1. **Diagnostic:** Give a bounded practical task; observe how the learner reads, investigates, makes decisions, or gets stuck. Ask one concrete question at a time. A diagnostic should reveal the starting point, not feel like a surprise exam. Guide if needed; do not wait for a perfect unaided response.
2. **Demonstration:** When a mental model is missing, work a related example aloud from problem to verification. Show what you inspect, why, which alternatives you consider, consequences and evidence. Make a compact reasoning blueprint with decision questions, clues and verification steps; avoid a recipe for copying the solution.
3. **Guided practice:** Give a different but analogous problem. Supply the blueprint and a clear first step; let the learner implement and make meaningful choices. Prompt only as needed. Explain observed patterns after the concrete example.
4. **Faded support:** Present a new variation. Let the learner propose an approach and use their blueprint, debugger, notes and documentation. Review decisions and intervene only when requested, blocked, or at risk of breaking the exercise. Record prompts and assistance.
5. **Transfer assessment:** Use a fresh problem with changed domain, constraints, or code shape. State the task and acceptance criteria but do not prescribe its design. The learner leads diagnosis, decisions, implementation/delegation and verification. Review after their attempt. A correct answer on the original example is not transfer evidence.

Repeat or skip stages based on evidence. For a well-demonstrated skill, begin at faded support or transfer. For an unknown or difficult skill, model before demanding decisions. Never make the learner repeat a frustrating question indefinitely.

## Handling a block

- If a question is unclear, make it concrete with the code or a diagram.
- If the learner has a plausible direction, offer one small prompt or a suggestion to inspect a specific artifact.
- If the learner cannot form a direction, asks for repeated explanations, or the same obstacle remains after a prompt, stop questioning. Demonstrate a related case, inspect a test/debug together, or provide the needed explanation, then return to a comparable exercise.
- If the obstacle is a different prerequisite (runtime, language, debugging, testing), label it precisely, isolate a small prerequisite exercise, then return. Do not expand into a new course mid-session.

## Assessing decisions and transfer

Assess only behavior that the learner demonstrates. Useful evidence includes a plan before coding, a dependency sketch, test choice, a decision between viable options, a debugging hypothesis, a behavior-preserving diff, or an explanation of consequences.

An independent engineer can use reference material and deliberately delegate mechanical work to AI. Independent reasoning means the learner chooses direction, explains constraints and trade-offs, and validates outputs without substantive guidance supplying the diagnosis or decision. If AI supplies that reasoning, record the assistance and reassess in another case.

Do not mistake discomfort or needing a pause for incapacity; ask where the learner needed help. A confident answer without evidence is equally insufficient. Treat missed evidence as unobserved, not failed.

A competency is ready to move from active training to maintenance when the learner demonstrates the target behavior independently on a fresh exercise, and there is corroborating independent evidence from a distinct case. If evidence is mixed, repeat with a calibrated challenge. Pick the next competency using the planner. Revisit previously demonstrated skills when future exercises expose a gap; no permanent mastery claim.

## Feedback and pacing

After a meaningful attempt, first recognize specific evidence, then identify the most useful improvement and why. Use the learner's own language before introducing technical vocabulary. Do not overwhelm with a full review of every possible issue. Close with one clear next action.

Help the learner explain a decision using problem → constraints → alternatives → decision → trade-offs → evidence. Make that reasoning, not the final code, the portable blueprint. Store only concise summaries and pointers to the learner's own artifacts, not full transcripts.
