# Audits and pruning

Preserve the decisions that matter to the person relying on the instruction. An edit that changes the task, user control, or evidence received is a **policy change**: surface it as a proposal unless already requested.

## Check both directions

Could the rewrite admit a result the person would reject? Could it rule out an approach they would accept? Compare a realistic case on each side when the distinction is easy to lose.

| Existing instruction | What depends on it | Rewrite |
| --- | --- | --- |
| "Return JSON." | A service parses the response against a schema. | "Return only JSON conforming to the service's response schema." |
| "Return JSON." | A buyer wants to compare prices and exclusions at a glance. | "Make prices and exclusions easy to compare across offers." |
| "Compare three options before changing the design." | The team needs a defensible decision. | "Explain the trade-off that makes the proposed design fit our constraints." |
| "Compare three options before changing the design." | A committee must vote on three designs before a change. | "Give the committee three comparable designs for a vote before making the change." |

When the reason behind an explicit requirement is unknown, preserve it rather than guessing away a hidden dependency.

## Diagnose by runtime symptom

Start from what went wrong in a real run (or a concrete risk in the text), name the failure mode, and apply the smallest fix:

| Observed symptom | Failure mode | Smallest fix |
| --- | --- | --- |
| Model obeys the rule even when it is deleted | **No-op** | Delete the whole sentence (outside protected boundaries), or upgrade a weak leading word. |
| Agent rushes an early step to reach visible later steps | **Premature completion** | Sharpen the completion bound first; if irreducibly fuzzy, split by sequence across a real context boundary. |
| Agent skips required linked material across runs | **Weak pointer** | Sharpen trigger wording first; inline only if sharpening fails. |
| Agent keeps performing the banned behavior | **Negation** | Rewrite as a positive target; pair hard limits or anti-pattern tells with the replacement. |
| Agent guesses instead of reading state, hunts endlessly for files, or repeats mechanical bugs | **Environment gap** | Fix information access, add a navigation pointer, wire an existing check, or add a mechanical guardrail before adding prose (see [Repo guidance](repo-guidance.md)). |
| One rule drifts across sections or outweighs unrelated work | **Duplication** | Keep one home; link or repeat only the leading word elsewhere. |
| Agent misses a caveat or exception located far from the rule | **Scattering** | Co-locate definition, rules, and caveats under one heading. |
| Agent misses live rules buried in a long, unique doc | **Sprawl** | Move branch material behind context pointers or split by branch or sequence. |
| Agent follows outdated paths, commands, or retired conventions | **Stale cache / Sediment** | Delete cheap environment lookups and obsolete rules in place; leave a pointer only when needed. |
| Output fails on an author-invented metric, format, or extra deliverable | **Ungrounded obligation** | Delete it, or surface it as an explicit policy proposal. |

## Pruning and scope discipline

- **Behavior-first pruning (never "streamline"):** asking a model to "shorten" or "streamline" optimizes for visible length and silently cuts load-bearing constraints. Apply the behavioral `no-op` test sentence by sentence instead.
- **Model-upgrade pass:** when upgrading models, run a `no-op` pass instead of rewriting from scratch or over-fitting to one model. Delete folder tours, step-by-step nudges, and workarounds for past model mistakes once the current model handles them reliably; keep non-obvious invariants and judgment anchors that cannot be read from code or checked mechanically.
- **Two-part bar for adding rules:** add or keep a steering rule only when **both** hold: (1) it addresses an **observed failure** (or an irreversible external risk), not a hypothetical "it would be better if", and (2) it belongs in **this instruction** rather than a single user's or repo's `AGENTS.md` or a harness setting.

## Reporting and replay

In audit reports, separate **observed failures** from **plausible risks** alongside each passage's failure mode and smallest fix.

Because `no-op` is model-relative, settle behavioral disagreements by running the instruction rather than debating it: replay the same input on the same repository snapshot and model, changing one rule at a time (without the author's explanation). Judge observable outcome, tool calls, and cost against the original need, remove rules that make no measurable difference, and repeat before claiming reliability.
