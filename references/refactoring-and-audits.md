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

Prefer mechanical enforcement for deterministic rules. Keep the current responsibility visible until equivalent enforcement exists and covers the relevant path. Moving a check into CI is a separate change when the request only covers prose.

## Reporting and evidence

For an audit, link the exact passage to a concrete failure and the smallest correction. Separate observed failures from plausible risks. No change is a valid verdict.

When a behavioral claim matters, try the same input with and without the instruction. Give the resulting prompt to an executor without the author's explanation. Judge what the executor does against the original need. Repeat before claiming reliability.
