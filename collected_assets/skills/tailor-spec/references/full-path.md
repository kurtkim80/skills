# Full path

Three phases, each with its own review gate. The Planning Rules in `SKILL.md` apply throughout.
Read only the template(s) of the current phase.

## Phase 1: Requirements

Use `requirements.md`. Focus on user value and externally visible behavior.

- Write the intent: who benefits, what they need, and why it matters
- Include edge cases, failure modes, and explicit out-of-scope items

Stop and ask: "Does this look right? Should I proceed to design?"

## Phase 2: Design and test plan

Only after requirements are approved. Write both documents and review them together, because
deciding how a requirement will be observed often changes the design that has to support it.

Use `design.md`.

- Describe the technical approach: components, interfaces, data flow, constraints
- Cover data model changes, integration points, dependencies, error handling
- Record the tradeoffs behind each decision, the risks, and what needs user confirmation
- Fill the coverage table. If existing behavior already satisfies a criterion, record that behavior as its coverage. If the feature no longer needs a criterion, withdraw it in requirements review instead of excluding it here

Then use `test-plan.md`. Feed anything that constrains verification back into the design's
testability section.

Stop and ask: "Does this design and test plan work? Should I proceed to tasks?"

## Phase 3: Tasks

Only after the design and test plan are approved. Use `tasks.md`.

- Break work into ordered, implementable tasks that produce visible progress
- Add tasks for the fixtures or environment the test plan depends on
- Note dependencies and sequencing so implementation does not stall later
- Do not restate the verification matrix. It lives in `test-plan.md`

Stop and ask: "Does this plan look good? Should I start implementing?"
