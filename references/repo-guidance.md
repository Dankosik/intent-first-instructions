# Repository guidance and enforcement

Design repository instruction systems around **context pressure**, **environment-first fixes**, and **irreversibility**.

## Context-pressure placement

Implementation agents carry the highest context pressure (exploration, editing, debugging); review agents carry the lowest (a diff with minimal exploration). Place each rule at the lowest-cost layer that still enforces it. Anything needed in one session out of ten pays `context load` in the other nine: push it behind a context pointer.

| Layer | What belongs here | Keep out |
| --- | --- | --- |
| **Root file (`AGENTS.md` / `CLAUDE.md`)** | Navigation pointers, critical non-obvious invariants, cross-harness fallback lines for hard stops. | Style catalogues, branch tutorials, cheap environment caches. |
| **Review standards (`CODING_STANDARDS.md` / review rules)** | Judgment calls enforced on the diff (style consistency, architectural fit, smell baselines). | Deterministic checks a linter or CI already enforces. |
| **On-demand docs / skills** | Branch-specific workflows, domain glossaries, architecture maps behind sharp context pointers. | Universal invariants every session needs. |
| **Mechanical checks (hooks, linters, CI, harness deny)** | Deterministic rules and irreversible safety boundaries. | Subjective judgment calls. |

Separate engineering principles, code placement, operating permissions, and project scope when they have different owners or apply to different tasks. Split files only when this improves retrieval or maintenance.

## Environment-first fixes

Before adding prose after a failed session, check four environment levers that beat new wording:

- **Information access:** did the agent lack access to crucial runtime state (dev-server logs, read-only service output, reproducible error traces)? Prompting cannot cure blindness.
- **Unwired existing checks:** inspect `package.json`, build scripts, and CI workflows first. An existing check that sits unwired or silently broken is the finding, not a reason to invent a second one.
- **Navigation pointers:** add a one-line pointer only when exploration repeatedly burns tool calls finding a file or misses a hidden dependency.
- **Tool economy:** streamline token-heavy CLIs or MCPs instead of lecturing the agent to be brief.

## Human docs vs agent docs

Keep human orientation out of always-loaded agent files:

- **Agent-facing docs** (`AGENTS.md`, `CODING_STANDARDS.md`, `SKILL.md`): precision, boundaries, and pointers; no marketing, onboarding prose, or tutorial narration.
- **Human-facing docs** (`README.md`, architecture/skill guides): relieve `cognitive load` (what it does, when to reach for it, common questions, external `"it's working if"` tells, where it fits) without copying the agent runbook.

## Domain vocabulary and institutional memory

- **Shared domain vocabulary (`GLOSSARY.md`):** keep it devoid of implementation details; pair each canonical term with `_Avoid_` synonyms and `Rejected framings`. Separate passive reading (a one-line prose pointer) from active domain modeling (challenging terms, testing edge-case scenarios, updating the glossary, writing ADRs).
- **Institutional memory (ADRs and `.out-of-scope/`):** record an architectural decision or rejected idea only when all three hold: **hard to reverse**, **surprising without context**, and **the result of a real trade-off**. Delete superseded entries in place (git keeps history); when a decision changes, record the dropped approach in the new ADR's alternatives and delete the old file.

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
