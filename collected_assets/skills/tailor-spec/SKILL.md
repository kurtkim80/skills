---
name: tailor-spec
description: "Spec-driven workflow for shaping a feature before coding. Use when the user wants to plan a feature, change one in progress, close a finished one, write or update a spec, define requirements, work through design, plan verification, break work into tasks, or references `.specs/`."
---

# Spec-Driven Development

Turn a fuzzy feature request into an approved plan, build it, prove it, and keep a record of
what the system does.

## How it works

Everything lives in one of two places:

| Place | Holds | Lifetime |
|---|---|---|
| `.specs/features/<name>/` | Work in progress: what will change, how, and its proof | Until delivered |
| `.specs/system/` | What the system is now: behavior, business rules, architecture, and how to test it as a whole | Permanent |

In `system/`, `overview.md` covers the whole and indexes the domains. Each domain has one file, such as
`invoices.md`, with its rules, design and checks. A domain is a business responsibility with its own
rules and vocabulary, not a screen, technical layer or team.

A feature moves through these steps:

1. **Prepare** — read the repo rules, the active features and the system files involved
2. **Specify** — draft the spec, compact or full, and get approval at each gate
3. **Implement** — work through the tasks, each with its unit tests
4. **Verify** — prove every requirement, check for regressions, and mark the feature `Verified`
5. **Close** — with the user's agreement, update the system files and remove the feature folder

While a feature is open, keep iterating on the same spec, even after `Verified`. Once it is
closed, a later change opens a new feature, usually compact, that updates the same system files.

Name both in short kebab-case: a feature after the change (`invoice-csv-export`), a domain after its
business responsibility (`invoices`).

## What to Read

Besides the code, read exactly what the step lists. Do not open other files in `references/` or
`.specs/system/`.

| Step | Read |
|---|---|
| Prepare | Repo rules, `.specs/system/overview.md`, the domain files in `Affects`, `references/refinement.md`, and `references/overview.md` only if the project has no overview yet |
| Specify | The feature spec so far, `references/ears.md`, and `references/compact-spec.md` on the compact path or `references/full-path.md` and the template(s) of the current phase on the full one |
| Implement | The feature spec |
| Verify | The feature spec, plus the Verification sections of `overview.md` and the domain files in `Affects` |
| Close | The feature spec, `references/close-feature.md`, `overview.md`, the files in `Affects`, `references/ears.md` if writing a new system criterion, and the `references/domain.md` or `references/overview.md` template for a file that does not exist yet |

Choose `Affects` from the index in `overview.md`, without opening domains to decide. If another domain
turns out to be involved, add it to `Affects`, tell the user, and only then read it.

## Prepare

Do this once, before drafting. Repeat it when resuming in a later session or when repo guidance
may have changed.

**Read the repo rules.**

- Read `AGENTS.md`, `CLAUDE.md` or the equivalent, plus documents that could change the spec: `README`, `CONTRIBUTING`, architecture notes
- Treat the verification the project already requires — SAST, SCA, lint, coverage, mandatory review — as in force; do not restate it in the spec
- Follow the repo's own conventions over generic assumptions, and surface conflicts between rule sources instead of silently picking one

**Read the existing specs.**

- List `.specs/features/`. Mention any `Verified` feature still there, since the system files may be out of date
- Read `overview.md`, choose the affected domains from its index, and read those
- If the project has code but no `overview.md`, draft a short one from the code, tests and existing docs, using `references/overview.md`. Mark what you could not confirm. Present it at the first review gate. List every domain in its index, but write a domain file only when a feature touches it
- Resume older specs found directly under `.specs/<name>/` where they are

If the user only asks how something works today, answer from `overview.md` and the
relevant domain, point out any mismatch with the code, and do not start a feature.

**Decide where the request belongs.** If it is unclear which active feature owns it, ask.

- **Clarification** — the wording changes but no expected result does. Edit in place and keep approvals
- **Change to an active feature** — same goal, same delivery. Follow Changing an Active Feature
- **New feature** — a different goal, or work delivered separately. Create a new folder

**Refine.** Follow `references/refinement.md` even when the request looks clear. Ask only what the
repository and existing specs cannot answer safely. With nothing to ask, draft.

## Choosing the Weight

Two shapes. Decide which, and say so in a sentence. The user should never have to pick process vocabulary.

**Compact** — one `compact-spec.md`, one gate. This is the default. Start here unless the work
escalates it.

**Full** — four documents, three review gates. Escalate when any of these hold:

- spans components that are deployed or owned separately — several files inside one deployable unit does not count
- breaks compatibility on a public contract: API, CLI, schema, event — a backward-compatible addition does not count: an optional flag, a new field, an endpoint alongside the existing one
- data migration or irreversible state change — a migration that only adds, and that the feature can run without, does not count
- auth, permissions, secrets, or PII — the feature decides or stores it, rather than passing through what an existing mechanism already decided
- new external dependency or integration — a new service, protocol, or vendor, rather than another call against one already in use
- rollback is hard, slow, or unproven — the change would outlive a revert, not merely that nobody has reverted this area before

When a trigger is borderline, stay compact and say which one you weighed and why it fell short.
A compact spec can be promoted mid-flight; a full one spent on small work is already spent.

The first review gate covers the weight as well as the draft. If the user says it is the wrong
shape, change shape before continuing.

If the user asks for a specific weight, or for a single phase, do that instead.

A compact spec that outgrows itself gets split into the full set. Say why. Intent and criteria go to
`requirements.md`, design and risks to `design.md`, verification to `test-plan.md`, plan to
`tasks.md`. Keep IDs, system changes and their markers, carry across only work and evidence
that still hold, and open every document at `Draft` for review.

Full documents still at `Draft` may collapse into a compact spec if no trigger holds. Once any is
`Approved`, stay on the full path rather than discard a review the user already gave.

## Workflow

```text
compact:  prepare -> compact-spec.md -> review -> implement -> verify -> close
full:     prepare -> requirements.md -> review -> design.md + test-plan.md -> review -> tasks.md -> review -> implement -> verify -> close
```

Complete one phase at a time and stop for approval before the next. On the full path, only design
and test plan are written and reviewed together. Do not start implementation unless the user has
asked for it or approved moving past planning.

## System Changes

Every spec states what it changes in the system:

- **Based on** — the full commit the system files were read from, or `new` if there were none before this feature
- **Affects** — the domain files involved, plus `overview` when the architecture, a global rule or an end-to-end flow changes. The user reviews this list at the first gate

Mark only the criteria that touch existing behavior. An unmarked criterion is new.

```markdown
- **R1:** [changes invoices.R3] THE SYSTEM SHALL return the export of 50,000 rows within 5 seconds
- **R2:** [removes invoices.R5] THE SYSTEM SHALL accept exports above 10,000 rows
- **R3:** [preserves invoices.R1] WHEN the user selects Export THE SYSTEM SHALL download only the rows matching the active filters
- **R4:** [new in billing] WHEN a payment fails THE SYSTEM SHALL notify the account owner
```

Use `preserves` when the design changes but the behavior must not, as in a refactor. Name the domain
of a new criterion only when several are affected. Write the complete resulting behavior, not just
the difference. For a removal, write what must be observable once the old rule is gone. Mark
changed or removed seams the same way, in their matrix row.

## Requirement IDs

Every acceptance criterion gets a stable `R<n>` ID, cited by the design, verification rows and tasks it affects.

- Never renumber an approved ID. Append new criteria; mark removed ones `(withdrawn)`
- Keep the ID when the same obligation changes, such as a limit going from 10k to 50k rows. Withdraw it and add a new one when the behavior is different
- A withdrawn criterion keeps its ID but stops being active — no coverage, no verification row, no task
- Seams the design invents that no requirement names get `S<n>` IDs in the verification matrix
- Feature IDs are local until closing — name tests after the behavior they check, not after a feature-local `R<n>` or `S<n>`

Acceptance criteria are written in the EARS patterns in `references/ears.md`. That format is
fixed — both paths use it, and a spec never defines its own variant.

## Status

Every feature document carries a status line under its title:

```text
Status: Draft
```

Every document moves `Draft` → `Approved`: set `Approved` when the user approves that phase.
On resume, read the status and continue — never re-ask for approval on a phase already marked
`Approved`.

Two further states belong only to the document that owns the task list — `tasks.md` on the
full path, `compact-spec.md` on the compact one. No other document goes past `Approved`.

| Status | Set when |
|---|---|
| `Implemented` | Every task is checked and its unit tests pass |
| `Verified` | Every active `R<n>` row and every planned `S<n>` row is closed, the project's full automated suite (or its written regression policy) passes, and the standing gates are green |

A deferral does not earn `Verified`. The feature stays `Implemented` until the row closes or the
user agrees to drop the obligation, by withdrawing the `R<n>` or approving a design or test plan
without the `S<n>`.

Progress lives in the task checkboxes and the matrix `Status` column. The document status only
summarizes them.

## Planning Rules

These hold on both paths:

- Criteria are testable, specific, and cover failure and edge cases. Call out assumptions the user has not confirmed
- Design decisions and risks cite the IDs they serve or threaten
- Every active `R<n>` is addressed by the design, one matrix row and at least one task. A manual row needs no task for the check itself
- Choose the verification level from the boundary the requirement claims, not from what is easy to write. Requirements close at acceptance or integration level; a unit test never closes one
- Set mode independently of level: a manual check is still acceptance or integration scoped
- State the observable evidence, not the name of the code under test, and record thresholds and how they are measured
- Add an `S<n>` row for a seam no requirement names, so a break points at a component
- Write real steps for manual checks. If something cannot be verified, say why under Gaps & Deferrals instead of inventing a row
- Every `Automated` row has a task that produces it. Include migration, docs or rollout tasks when they matter
- Every task that produces code owns its unit tests, naming the behavior they pin down. They are mandatory, in any order within the task, and never deferred to a testing task at the end

**Compact:** write `.specs/features/<feature-name>/compact-spec.md` from
`references/compact-spec.md`. Stop and ask: "Does this look right? Should I start implementing?"

**Full:** follow `references/full-path.md`.

## Implement and Verify

Only after approval. Follow tasks in order, marking each `- [x]` when done. If implementation reveals missing or contradictory spec details, pause affected work, surface the gap, and update the spec before continuing.

Each task closes when its own unit tests pass. That is not the finish line. Before reporting the feature complete, work through the verification matrix and fill its Status column:

- Check each requirement against what actually got built, not against the task list
- Run the means the plan names, at the level it names; do not substitute a lower level because it passes and the real check is not written yet
- Fill each closed row's `Status` cell with `[x]` and the concrete evidence observed (command or check, key result); a bare `[x]` is not evidence
- Run the manual procedures rather than assuming them. When a manual check requires an action or environment only the user can run, present the steps, wait for their observed result, and keep the feature at `Implemented` until it is recorded
- Close the `S<n>` rows too; they are planned work, not optional
- Run the project's full automated suite, unless its written rules define another regression policy, plus the manual checks of `overview.md` and the domains in `Affects`. Suites that only run in CI must pass there. A failure in a behavior this feature does not explicitly change is a regression: fix it, or get approval to change that requirement
- Report failures plainly, with the output, instead of quietly widening the requirement
- If a requirement cannot be verified as planned, move it to the gaps section and let the user decide whether to defer it or revise the criteria

Run the project's standing gates as its rule files say. Their results belong in the pipeline, not
in the spec.

When every task, matrix row, system check and standing gate is closed, set the task-owning document to
`Verified`. If anything was deferred or a gate is failing, say so plainly instead of reporting
the feature complete.

## Changing an Active Feature

- Preserve `Approved` decisions unless the user asks to revisit them. If new repo instructions conflict with one, surface it before rewriting
- Show the before and after, plus the decisions, tasks and checks affected
- Follow the affected IDs through every document, and through shared interfaces and fixtures even where the IDs differ
- Reassess compact or full when scope, dependencies or risk change
- Give a new or changed requirement its verification row before touching tasks
- Reopen the affected tasks and matrix rows and mark their old evidence superseded. When unsure whether a check is affected, rerun it. Everything else keeps its evidence

Changing what a document *specifies* — a criterion, an approach, a matrix row — returns it to
`Draft` for approval, along with every downstream document the change reaches. A task-owning
document at `Implemented` or `Verified` returns with them.

Recording progress is not a specification change. Ticking a task, recording evidence and advancing
the status reset nothing.

## Close the Feature

Once a feature is `Verified`, ask: "Should I close this feature? I will update `<files>` and remove
its folder." Skip the question if the user already asked to close it. Then follow `references/close-feature.md`. If the user declines, leave the
folder and say that the system files do not reflect this delivery yet.

## Repo Integration

- Keep the spec in the repository with the code it describes, and reference its path in the change description
- Record the tracker issue in the spec when the project uses one

How changes are committed, integrated, reviewed and merged belongs to the project. Follow the rule files found while preparing; do not impose a Git workflow or invent a convention the repo has not chosen.

## Consistency Checks

At each review, before `Verified`, and before closing, read the documents and confirm:

- IDs are unique, and every reference points to an active one
- Every active `R<n>` traces through design, a task and a matrix row; every `S<n>` has a matrix row
- Each status matches the actual approvals, tasks and recorded evidence

Report problems by file and ID and fix them before advancing. A ticked box alone is not evidence.

## Quality Bar

Replace every placeholder with concrete detail from the request, and delete sections that do not apply rather than leaving them holding a placeholder. An empty section reads as unfinished work and hides which parts were genuinely considered.

The templates carry authoring notes as HTML comments. Delete them once they have been
followed — a committed spec contains the spec, not the instructions for writing one.

Good specs are specific enough that another engineer could implement from them, honest about assumptions and open questions, scoped so the work is achievable, and consistent across every document.

## Rules

- Spec files live in the repository, alongside the code
- One spec per feature, in its own folder
- Once `overview.md` exists, system files change only when a feature is closed
