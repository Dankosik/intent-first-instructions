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

## Hard-rule triage and irreversibility

Prose is advisory and fades across compaction. Audit `never`, `always`, and `must` rules across root files, skills, and subagents, and sort each by whether a single mistake can be undone:

- **Irreversible actions** (discarding uncommitted work, exposing secrets, merging, publishing, deploying, mutating shared state) → harness deny rules, sandbox/environment isolation, or branch protection.
- **Deterministic checks** (formatting, lint, banned APIs, type checks, invariant tests) → hooks, linters, or CI, with check and test files protected from casual edits.
- **Judgment calls** (architecture trade-offs, scope boundaries, review priorities) → prose beside their rationale so the model knows where the rule does not apply.

Enforcement placement rules:

- **Match scope:** keep a rule that applies to one skill or subagent out of a repo-wide deny list.
- **Cross-harness fallback:** local harness settings may not carry into cloud runs or other agents; keep one plain-language line in the root file while keeping the hard stop in CI or branch protection.
- **Explicit escape hatch:** pair every hard prohibition with what to do if it blocks the task (stop and report rather than routing around it).
- **No blind removal:** keep prose responsibility visible until equivalent mechanical enforcement exists and covers the relevant path. Moving a check into CI is a separate change when the request covers only prose.
- **Incident-to-rule ratchet:** promote recurring failures (seen more than once in reviews or reverts) into a test or lint rule first; add one prose line only when automation cannot catch the issue.

## Autonomous verification and review loops

When instructions govern unattended or multi-round loops, close the failure modes a human in the loop would catch casually.

### Verification

- Prefer end-to-end, property, or differential checks over easily satisfied unit mocks for concrete behavioral requirements.
- Pair automated checks with a real-run check (including a case that must fail) when runtime behavior matters.
- Cap automated **retry loops** so an unpassable check stops and reports instead of looping indefinitely.

### Review instructions

- Define what counts as a real failure in this repo and require file-and-line evidence.
- State each custom rule as an invariant plus an explicit **safe path** described by outcome, not volatile function names.
- Skip generated and CI-checked files so review focuses on judgment.
- Separate independent evaluation axes (for example, Standards vs Spec) into separate passes or subagents so one axis cannot mask the other.
- Cap nits and **review rounds** so an autonomous fix loop terminates cleanly, without putting arbitrary word caps on real findings that silently drop issues on large diffs.
- Verify new review rules against three cases: a real violation, a safe counterexample, and an unrelated diff.
- Load review rules from the protected default branch whenever the review gates merges.

## Subagents and sequence boundaries

- **Fresh context window:** when dispatching a review, verification, or isolated research subagent, state explicitly to start it with a **fresh context window**. Harnesses that fork the parent conversation by default leak author reasoning into the reviewer, defeating independence.
- **Sparse pointer-based briefs:** pass subagents **context pointers** (spec, ticket, diff command, commits, files) rather than duplicated prose dumps; inline only rules the subagent cannot otherwise access.
- **Splitting by sequence:** when an irreducibly fuzzy step still triggers **premature completion** after sharpening its bound, split across a real context boundary (a handoff file or a fresh subagent); an inline call keeps later steps in context and clears nothing.
- **Harness responsibility:** do not add prose guards to compensate for harness-level bugs or controls (such as subagent recursion depth limits); those belong in the harness, not repeated across instruction files.
