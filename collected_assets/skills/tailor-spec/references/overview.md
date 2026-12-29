# System: [Name]

<!-- Creates `.specs/system/overview.md`. Keep it to about one page: only what spans domains.
If the repo already documents its architecture or test commands, link to them. -->

## Purpose

[What the system does and for whom, in one or two sentences.]

## Domains

<!-- One line per domain, specific enough to choose the right ones without opening them. List
domains without a file too, marked `(not documented yet)`. -->

- [Domain](domain.md) — [behaviors and data it owns]

## Architecture

- [Main parts and how data flows between them] _(R1)_

## Requirements

<!-- Global rules and end-to-end flows across domains, in the format of `ears.md`. -->

- **R1:** [rule that holds everywhere]
- **R2:** [flow that crosses domains]

## Verification

Run everything: [command, or link to where it is documented]

| ID | Level | Mode | Means | Observable evidence |
|---|---|---|---|---|
| R1 | Acceptance | Automated | [Test name] | [What is observed] |
| R2 | Acceptance | Automated | [Test name] | [What is observed] |
