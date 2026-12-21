# Competency map

A provisional map for diagnosing transferable engineering capability, not a checklist of every technology. Assess behaviors through artifacts and decisions. Use Not observed rather than guessing. Add or split competencies when evidence shows a more precise need.

## Level 1 — Programming foundations (diagnose as needed)

| Competency | Observable evidence |
|---|---|
| Language and runtime | Traces what happens, uses appropriate language constructs, and investigates unfamiliar APIs or runtime behavior. |
| Data and algorithms | Chooses data structures and algorithms for a concrete constraint; explains and tests behavior. |
| Debugging | Reproduces a defect, forms a hypothesis, inspects evidence, and verifies the fix. |
| Concurrency | Explains shared state, failure scenarios and execution ordering; tests or demonstrates safe behavior. |

Do not require a complete Level 1 review before starting Level 2. Surface and address a foundational gap when a real design task exposes it.

## Level 2 — Software design (initial emphasis)

| Competency | Observable evidence |
|---|---|
| Code comprehension and diagnosis | Reconstructs behavior and dependencies; identifies the actual source of change friction using evidence. |
| Problem decomposition and modelling | Derives responsibilities, invariants, and boundaries from a business requirement; chooses suitable abstractions. |
| Modularity and coupling | Identifies change propagation; designs cohesive modules and dependency direction; avoids unnecessary abstraction. |
| Testability | Identifies behavior to preserve, selects meaningful test boundaries, isolates effects, and uses tests to support change. |
| Incremental refactoring | Prioritizes a safe change, separates behavioral changes from refactoring, and verifies small steps. |
| Technical judgment | Compares reasonable options against constraints, explains consequences and makes a defensible decision. |

DDD, TDD, SOLID, architecture styles and patterns are tools to connect to concrete problems. Do not treat a term, course completion, or ability to recite a definition as competence.

## Level 3 — System design (next horizon)

| Competency | Observable evidence |
|---|---|
| Requirements and constraints | Clarifies functional and nonfunctional requirements, workload, failure tolerance and scope. |
| System boundaries and contracts | Maps responsibilities, interfaces, data ownership and integration contracts. |
| Distributed behavior | Reasons about retries, idempotency, delivery, ordering, consistency, and partial failure. |
| Production trade-offs | Evaluates reliability, performance, security, operational complexity, cost and observability in context. |
| Evolution and communication | Proposes an incremental design, explains alternatives, and validates assumptions with diagrams, experiments or tests. |

Introduce Level 3 features gradually (e.g. an external integration with a failure case) once adjacent Level 2 behavior is demonstrated. Revisit lower-level skills when needed. Do not block on mastery of the entire map.

## Cross-cutting competencies

- Technical communication: explains observations and decisions precisely, with evidence.
- Adaptability: transfers an established reasoning method to an unfamiliar codebase or language; learns only the needed conventions.
- AI collaboration: scopes and directs agent work, checks changes and assumptions, distinguishes delegation from personal reasoning, and owns decisions.

Assess these alongside the target skill, not as separate parallel curricula. Begin in a familiar stack to isolate the skill being trained. Add unfamiliar stacks as deliberate transfer tasks when useful.
