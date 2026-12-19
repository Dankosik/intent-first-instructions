# Refactoring and auditing instructions

Preserve the decisions that matter to the person relying on the instruction. An edit that changes the task, the user's control or the evidence they receive is a policy change. Surface it as a proposal unless already requested.

## Check both directions

Could the rewrite admit a result the person would reject? Could it rule out an approach they would accept? Compare a realistic case on each side of the distinction when it is easy to lose.

| Existing instruction | What depends on it | Rewrite |
| --- | --- | --- |
| “Return JSON.” | A service parses the response against a schema. | “Return only JSON conforming to the service's response schema.” |
| “Return JSON.” | A buyer wants to compare prices and exclusions at a glance. | “Make prices and exclusions easy to compare across offers.” |
| “Compare three options before changing the design.” | The team needs a defensible decision. | “Explain the trade-off that makes the proposed design fit our constraints.” |
| “Compare three options before changing the design.” | A committee must vote on three designs before a change. | “Give the committee three comparable designs for a vote before making the change.” |

When the reason is unknown, avoid inventing it. Preserve an explicit requirement if its removal could break a dependency.

## Repository guidance

Separate engineering principles, code placement, operating permissions and project scope when they have different owners or apply to different tasks. Split files only when this improves retrieval or maintenance.

### Hard-rule triage and irreversibility

Prefer mechanical enforcement for deterministic rules: prose is advisory and fades across compaction. Audit `never`, `always`, and `must` lines across root files, skills, and subagents, and sort each by whether a single mistake can be undone:

- **Irreversible actions** (discarding uncommitted work, exposing secrets, merging, publishing, deploying, or mutating shared state) belong in harness deny rules, sandbox or environment isolation, or branch protection.
- **Deterministic checks** (formatting, lint, type checks, invariant tests) belong in hooks, linters, or CI, with the check and test files protected from casual edits.
- **Judgment calls** (architecture trade-offs, scope boundaries, review priorities) stay in prose beside their rationale so the model knows where the rule does not apply.

Match enforcement scope to rule scope: keep a rule that applies to one skill or subagent out of a repo-wide deny list. Because local harness settings may not carry into cloud runs or other agents, keep one plain-language line in the root instruction file while keeping the hard stop in CI or branch protection. Pair every hard prohibition with an explicit escape hatch (stop and report if the rule blocks the task rather than routing around it). Keep the current responsibility visible until equivalent enforcement exists and covers the relevant path. Moving a check into CI is a separate change when the request only covers prose.

### Model-drift pruning and incident rules

Re-audit reusable instructions when upgrading models. Remove folder tours, step-by-step nudges, all-caps emphasis, and workarounds for past model mistakes once the current model reads the codebase or chooses steps reliably; stale guardrails over-trigger and pull capable models off course. Keep non-obvious invariants and judgment anchors that cannot be read from the code or checked by a linter.

When turning past bugs into rules, promote recurring failures (seen more than once in reviews or reverts) into a test or lint rule first, and add one prose line only when automation cannot catch the issue.

### Autonomous verification and review loops

When instructions govern unattended or multi-round loops, close the failure modes a human in the loop would catch casually:

- **Verification:** for concrete behavioral requirements, prefer end-to-end, property, or differential checks over easily satisfied unit mocks, pair automated checks with a real-run check (including a case that must fail) when runtime behavior matters, and cap automated retry loops so an unpassable check stops and reports instead of looping indefinitely.
- **Review instructions:** define what counts as a real failure in this repo, state each custom review rule as an invariant plus an explicit **safe path** (described by outcome, not volatile function names), require file-and-line evidence, skip generated and CI-checked files, and cap nits and review rounds so an autonomous fix loop cannot spin indefinitely. Verify new review rules on three cases (a real violation, a safe counterexample, and an unrelated diff), and load review rules from the protected default branch when the review gates merges.

## Reporting and evidence

For an audit, link the exact passage to a concrete failure and the smallest correction. Separate observed failures from plausible risks. No change is a valid verdict.

When a behavioral claim matters, replay the same input on the same repository snapshot and model changing one rule at a time (without the author's explanation). Judge observable outcome, tool calls, and cost against the original need, remove rules that make no measurable difference, and repeat before claiming reliability.
