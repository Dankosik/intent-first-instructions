# Repository guidance, enforcement, and autonomous loops

Design repository instruction systems around **context pressure**, **irreversibility**, and **clean context boundaries**.

## Context-pressure placement

Implementation agents carry the highest context pressure (exploration, editing, debugging); review agents carry the lowest (a diff with minimal exploration). Place each rule at the lowest-cost layer that still enforces it:

| Layer | What belongs here | Keep out |
| --- | --- | --- |
| **Root file (`AGENTS.md` / `CLAUDE.md`)** | Navigation pointers, critical non-obvious invariants, cross-harness fallback lines for hard stops. | Style catalogues, branch tutorials, cheap environment caches. |
| **Review standards (`CODING_STANDARDS.md` / review rules)** | Judgment calls enforced on the diff (style consistency, architectural fit, smell baselines). | Deterministic checks a linter/CI already enforces. |
| **On-demand docs / skills** | Branch-specific workflows, domain glossaries, architecture maps behind sharp context pointers. | Universal invariants every session needs. |
| **Mechanical checks (hooks, linters, CI, harness deny)** | Deterministic rules and irreversible safety boundaries. | Subjective judgment calls. |

Separate engineering principles, code placement, operating permissions, and project scope when they have different owners or apply to different tasks. Split files only when this improves retrieval or maintenance.

- **Shared domain vocabulary:** when overloaded terms cause verbosity or drift, keep a tight domain glossary (`GLOSSARY.md`) pairing each canonical term with `_Avoid_` synonyms or `Rejected framings`; separate passive reading (a one-line pointer) from active domain modeling.
- **Institutional memory (ADRs and `.out-of-scope/`):** record architectural decisions or rejected ideas only when all three hold: **hard to reverse**, **surprising without context**, and **the result of a real trade-off**. Delete superseded entries in place (git keeps history).

## Hard-rule triage and irreversibility

Prose is advisory and fades across compaction. Audit `never`, `always`, and `must` rules across root files, skills, and subagents, and sort each by whether a single mistake can be undone:

- **Irreversible actions** (discarding uncommitted work, exposing secrets, merging, publishing, deploying, mutating shared state) → harness deny rules, sandbox/environment isolation, or branch protection.
- **Deterministic checks** (formatting, lint, banned APIs, type checks, invariant tests) → hooks, linters, or CI, with check and test files protected from casual edits.
- **Judgment calls** (architecture trade-offs, scope boundaries, review priorities) → prose beside their rationale so the model knows where the rule does not apply.

Enforcement placement rules:

- **Match scope:** keep a rule that applies to one skill or subagent out of a repo-wide deny list.
- **Cross-harness fallback:** local harness settings may not carry into cloud runs or other agents; keep one plain-language line in the root file while keeping the hard stop in CI or branch protection.
- **Explicit escape hatch:** pair every hard stop with the stop-and-report path to take when it blocks the task.
- **Transition safely:** keep prose responsibility visible until equivalent mechanical enforcement exists and covers the relevant path. Moving a check into CI is a separate change when the request covers only prose.
- **Incident-to-rule ratchet:** promote recurring failures (seen more than once in reviews or reverts) into a test or lint rule first; add one prose line only when automation cannot catch the issue.

## Autonomous verification and review loops

When instructions govern unattended or multi-round loops, close the failure modes a human in the loop would catch casually.

### Verification

- Prefer end-to-end, property, or differential checks over easily satisfied unit mocks for concrete behavioral requirements.
- Pair automated checks with a real-run check (including a case that must fail) when runtime behavior matters.
- Ground factual and diagnostic claims in **primary sources** (live code, official specs, reproduced runs, URLs opened in the current session) rather than secondary summaries or memory.
- Cap automated **retry loops** so an unpassable check stops and reports instead of looping indefinitely.

### Review instructions

- Define what counts as a real failure in this repo and require file-and-line evidence.
- State each custom rule as an invariant plus an explicit **safe path** described by outcome, not volatile function names.
- Skip generated and CI-checked files so review focuses on judgment.
- Separate independent evaluation axes (for example, Standards vs Spec) into separate passes or subagents, and **keep their reports separate during aggregation** rather than merging or reranking findings across axes.
- State precedence explicitly when pairing repo rules with a general baseline: **documented repo standards override the baseline**, and hard violations stay distinct from judgment calls.
- **Fail fast before parallel fan-out:** validate refs, inputs, and non-empty diffs in the orchestrator before spawning parallel reviewer subagents.
- Cap nits and **review rounds** so an autonomous fix loop terminates cleanly, keeping real findings uncapped so large diffs never drop issues.
- Verify new review rules against three cases: a real violation, a safe counterexample, and an unrelated diff.
- Load review rules from the protected default branch whenever the review gates merges.

## Subagents, durable briefs, and context boundaries

- **Primary vs secondary sources (when to stay vs split):** every compaction or handoff converts a **primary source** (full session reasoning) into a lossy **secondary source**, risking confident errors on flattened decisions. Stay in one unbroken window (within the model's sharp reasoning budget) when the next phase relies on verbatim reasoning (such as discovery → spec). Reset or open a **fresh context window** when prior exploration is disposable, when independence matters (review, verification, isolated research — explicit wording prevents harnesses that fork by default from leaking author reasoning), or when sequence splitting is needed (see [`SKILL.md`](../SKILL.md#completion-criteria-and-sequence-boundaries)).
- **Live pointer briefs vs durable briefs:**
  - For **live subagents**, pass sparse **context pointers** (spec, ticket, diff command, commits, files) and inline only rules the subagent cannot otherwise access.
  - For **durable async briefs** (queued tickets, specs, agent-ready issues), choose **durability over precision**: anchor on behavioral contracts, public interfaces, types/config shapes, current vs desired behavior, independently testable acceptance criteria, and explicit `Out of scope`, omitting volatile file paths and line numbers. Inline a trimmed snippet (state machine, schema, type shape) only when it pins a decision more precisely than prose can.
  - For **handoff documents**, timestamp when claims were true and instruct the next executor to verify live repository or tracker state before acting.
- **Harness responsibility:** leave harness-level bugs and controls (such as subagent recursion depth limits) to the harness rather than repeating advisory prose guards across instruction files.
