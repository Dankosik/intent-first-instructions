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

When the reason behind an explicit requirement is unknown, preserve it rather than guessing away a hidden dependency.

## Diagnose by failure mode

Name the failure mode first, then apply the smallest fix:

| Failure mode | Signal | Fix |
| --- | --- | --- |
| **No-op** | The target model already obeys this by default (outside protected safety/permission boundaries). | Delete the whole sentence, or upgrade a weak leading word. |
| **Duplication** | One meaning appears in multiple places, inflating its weight and creating drift. | Keep one owner; link or reuse the leading word elsewhere. |
| **Scattering** | One concept's definition, rules, and caveats are spread across headings. | Co-locate them under one heading. |
| **Sediment** | Stale rules pile up because adding feels safe and deleting feels risky. | Delete obsolete rules or ADRs in place instead of adding `DEPRECATED` labels; git keeps history. |
| **Sprawl** | Every line is live and unique, yet length thins attention. | Disclose branch reference behind context pointers or split by branch/sequence. |
| **Stale cache** | Restates cheap local lookups (`package.json`, layout, `--help`). | Delete and rely on the environment, or leave a one-line pointer. |
| **Weak pointer** | Must-have linked material is skipped across runs. | Sharpen trigger wording first; inline only if that fails. |
| **Negation** | Prohibitions keep activating the forbidden behavior ("elephant effect"). | Rewrite as the positive target; reserve bans for hard limits paired with the target. |
| **Ungrounded obligation** | Author-invented deliverable, metric, or restriction with no basis in user intent. | Remove, or surface as an explicit policy proposal. |

## Pruning discipline

- **Behavior-first pruning (instead of "streamlining"):** asking a model to "shorten" or "streamline" optimizes for visible length and silently cuts load-bearing constraints; run the behavioral **no-op** test sentence by sentence instead.
- **Model-upgrade no-op pass:** when upgrading models, run a no-op pass instead of rewriting from scratch or over-fitting to one model. Delete folder tours, step-by-step nudges, and workarounds for past model mistakes once the current model handles them reliably; keep non-obvious invariants and judgment anchors that cannot be read from code or checked mechanically.
- **Observed failure over hypotheticals:** add or keep a steering rule only for an observed failure or an irreversible external risk, rather than speculative "it would be better if" hedges.

## Reporting and replay

In audit reports, separate observed failures from plausible risks alongside each passage's failure mode and smallest fix.

When a behavioral claim matters, settle it by running the instruction rather than debating it: replay the same input on the same repository snapshot and model, changing one rule at a time (without the author's explanation). Judge observable outcome, tool calls, and cost against the original need, remove rules that make no measurable difference, and repeat before claiming reliability.
