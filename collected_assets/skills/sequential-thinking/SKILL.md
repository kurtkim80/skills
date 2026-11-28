---
name: sequential-thinking
description: Apply structured step-by-step reasoning with explicit thought revision, hypothesis branching, and dynamic scope adjustment for complex multi-stage problems. Use when decomposing ambiguous architecture, debugging, or planning problems with unknown scope; do not trigger for simple factual lookups or straightforward single-step edits.
---

# Sequential Thinking

Solve complex, ambiguous, or multi-constraint problems through explicit, revisable reasoning chains before committing to implementation.

## When to Use

- Multi-stage architectural trade-offs or root-cause debugging across interacting components
- Problems whose scope, edge cases, or constraints become clearer only mid-analysis
- Decisions requiring exploration of competing solution branches and explicit backtracking
- Skip for trivial edits, direct file reads, or single-step factual answers.

## Reasoning Protocol

1. **Estimate Initial Scope:** State the problem boundary and an initial estimate of reasoning steps (`thought 1/N`). Treat `N` as adjustable as hidden constraints emerge.
2. **Decompose One Step at a Time:** Each step should either narrow uncertainty, verify an assumption against evidence (code, logs, constraints), or eliminate a candidate hypothesis.
3. **Revise Explicitly Instead of Silently Pivoting:** When new evidence invalidates an earlier step, record a `Revision of step K` stating what changed and which downstream assumptions must be re-evaluated.
4. **Branch When Trade-Offs Diverge:** Open labeled branches (`Branch A` vs. `Branch B`) for mutually exclusive architectures, evaluate each against concrete criteria (correctness, latency, complexity, reversibility), and prune losing branches explicitly.
5. **Converge to Verification:** Only exit the reasoning loop once a testable hypothesis or concrete implementation plan accounts for all discovered constraints.
6. **Use Tooling When Available:** If a `sequentialthinking` MCP tool is configured in the environment, drive the loop through that tool; otherwise follow this structured step/revision/branch protocol directly.

## Verification Checklist

- [ ] Root cause or chosen design verified against actual codebase/runtime evidence
- [ ] Invalidated assumptions explicitly revised rather than carried forward
- [ ] Selected branch states why alternatives were rejected

## Reference

Adapted for this repository's standards with reference to `mrgoonie/claudekit-skills` (`sequential-thinking`).
