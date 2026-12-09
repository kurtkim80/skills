# Refinement

Sweep broadly, ask selectively, specify sufficiently. Refine to reduce implementation risk,
not to remove every uncertainty.

## Sweep before asking

Many overlooked defects sit where one component meets one unusual condition, or where two
components meet. Questions rarely surface them; a sweep does, and turns most into defaults
rather than questions.

Settle only as much of the deployment shape as the feature depends on — single or
multi-user, local or networked, one tenant or many. List the components the request names
or necessarily affects, and cross each, and the boundaries between them, with the surfaces
it actually touches:

| Surface | Conditions |
|---|---|
| Business rules | ambiguous terms, conflicting rules, invariants, exceptions, eligibility, invalid state transitions |
| User workflows | alternate flows, cancel, correct, recover, incomplete operations, feedback |
| Files and paths | missing, permission denied, two spellings of one path, odd names, escaping the root, half-written, disk full |
| Parsed formats | one bad record among good ones, truncated, unknown or missing fields, delimiters inside values, encodings, empty, duplicates, hostile input |
| Text | empty or whitespace, very long, emoji and right-to-left, markup to escape, looks equal but is not |
| Numbers and money | zero denominator, boundaries, rounding, units, unknown vs zero, monetary precision |
| Time | time zones and DST, period edges, ties and ordering, implausible timestamps, deadlines |
| Identity | shared names, one thing under several names, dangling references, opaque external IDs |
| Collections | empty, exactly one, very many, partial failure, defined ordering, totals that add up |
| Remote services | timeout, service down, unexpected response, retries without repeated side effects, rate limits |
| Storage and state | store unavailable, interrupted multi-step write, concurrent edits, cache vs source of truth, migration |
| Access | unauthenticated, unauthorized, cross-tenant leakage, secrets or PII in logs |
| Quality limits | expected volume, latency, retention, accessibility — only where the user or context sets one |

The table is a discovery heuristic, not a coverage checklist: do not enumerate combinations,
write the sweep down, or expand scope to satisfy it. Compact looks at what the feature
plausibly meets; full at everything materially applicable.

A finding becomes an `R<n>` when it defines externally observable behavior or a verifiable
constraint the stakeholder cares about — no secrets in logs counts, a helper class does not.
Everything else is a design decision or an assumption.

## Settle every open point one way

- **Ask** — the answer changes the spec and is unsafe to guess. Business rules and facts
  about the user's world (data sensitivity, accounts, existing systems, compliance) land
  here most often
- **Recommend** — the answer changes the spec and a grounded default exists: write it into
  the draft, add it under `Assumptions / Open Questions` marked _recommended_, and name it
  when asking for review
- **Assume** — a low-risk, reversible choice that leaves the intent unchanged: record it
  under `Assumptions / Open Questions` with the reason
- **Exclude** — propose it under `Out of scope`; the review gate decides, and nothing the
  user asked for is dropped unilaterally
- **Drop** — no answer would change a criterion, decision, or verification row

## Ask once

Ask everything in one batch. Give a recommended answer only where there are grounds for one —
never for a fact only the user knows. Follow up only on a contradiction or a newly revealed
point that is unsafe to guess. With nothing to ask, draft.

For pilots and prototypes, refine only what the smallest implementation that tests the
hypothesis needs.

Stop when intent and scope are clear, every criterion is verifiable, a feasible
implementation path exists, and nothing open would make the implementation unsafe or wrong.
