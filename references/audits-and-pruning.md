# Audits and pruning

Preserve the decisions that matter to the person relying on the instruction. An edit that changes the task, the user's control, or the evidence they receive is a policy change: surface it as a proposal unless already requested.

## Check both directions

Could the rewrite admit a result the person would reject? Could it rule out an approach they would accept? Compare a realistic case on each side of the distinction when it is easy to lose.

| Existing instruction | What depends on it | Rewrite |
| --- | --- | --- |
| "Return JSON." | A service parses the response against a schema. | "Return only JSON conforming to the service's response schema." |
| "Return JSON." | A buyer wants to compare prices and exclusions at a glance. | "Make prices and exclusions easy to compare across offers." |
| "Compare three options before changing the design." | The team needs a defensible decision. | "Explain the trade-off that makes the proposed design fit our constraints." |
| "Compare three options before changing the design." | A committee must vote on three designs before a change. | "Give the committee three comparable designs for a vote before making the change." |

When the reason is unknown, avoid inventing it. Preserve an explicit requirement if removing it could break a dependency.

## Diagnose by failure mode

Name the failure mode first, then apply the smallest fix:

| Failure mode | Signal | Fix |
| --- | --- | --- |
| **No-op** | The target model already does this by default. | Delete the whole sentence (or upgrade a weak leading word). |
| **Duplication** | One meaning appears in multiple places, inflating its weight and creating drift. | Keep one owner; link or reuse a leading word elsewhere. |
| **Sediment** | Stale rules accumulate because adding feels safe and deleting feels risky. | Delete or replace obsolete layers in place. |
| **Sprawl** | Every line is live and unique, yet the file is too long and attention thins. | Disclose branch reference behind context pointers or split by branch/sequence. |
| **Stale cache** | Restates cheap local lookups (`package.json`, layout, `--help`). | Remove and rely on the environment, or leave a one-line pointer. |
| **Weak pointer** | Must-have linked material is skipped across runs. | Sharpen the pointer's trigger wording first; inline only if sharpening fails. |
| **Ungrounded obligation** | Author-invented deliverable, metric, or restriction with no basis in user intent. | Remove, or move to an explicit proposal if it changes policy. |

## Pruning discipline

- **Never "streamline":** asking a model to "shorten" or "streamline" optimizes for visible length and silently cuts load-bearing constraints; run the behavioral **no-op** test sentence by sentence instead.
- **Model-upgrade no-op pass:** when upgrading models, run a no-op pass instead of rewriting from scratch or over-fitting to one model. Delete folder tours, step-by-step nudges, and workarounds for past model mistakes once the current model handles them reliably; keep non-obvious invariants and judgment anchors that cannot be read from code or checked mechanically.
- **Observed failure over hypotheticals:** add or keep a steering rule only for an observed failure or an irreversible external risk, not for speculative "it would be better if" hedges.
- **Generalize after capturing a run:** instructions drafted right after completing one task usually over-fit to that repository, those files, and one-off examples. Keep the run as evidence, then deliberately strip session-specific details and rewrite for the class of task.

## Reporting and replay

For an audit, link each exact passage to a concrete failure mode and the smallest correction. Separate observed failures from plausible risks. No change is a valid verdict.

When a behavioral claim matters, settle it by running the instruction rather than debating it: replay the same input on the same repository snapshot and model, changing one rule at a time (without the author's explanation). Judge observable outcome, tool calls, and cost against the original need, remove rules that make no measurable difference, and repeat before claiming reliability.
