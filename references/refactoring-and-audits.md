# Refactoring and Auditing Existing Instructions

Apply this reference when auditing or rewriting an existing `AGENTS.md`, `CLAUDE.md`, coding standard, workflow doc, or skill suite.

## The Guardrail-vs-Choreography litmus test

Ask two questions for every imperative rule:

1. **What breaks if the agent takes a different path to the same outcome?**
   - If a real invariant breaks (data loss, secret leak, broken contract, CI failure, hardware OOM, Git corruption), it is a **guardrail**: keep it crisp and explicit.
   - If only the agent's internal process changes (search order, number of alternatives compared, review tag syntax, question count per turn), it is **choreography**: rewrite as intent and quality bar.
2. **Would a strong model already do this without being told?**
   - If yes, it is a **no-op**: delete the whole sentence.
   - If it can be checked deterministically by a compiler, linter, or script, move it to CI (**mechanical-first ratchet**) and delete the prose.

## Before and after: choreography to intent

| Choreography (over-constrains the path) | Intent-first (sets the bar, frees the path) |
| --- | --- |
| "Before coding, check sibling modules, then check `knowledge/`, then read RFCs, then check memory and concurrency limits." | "For non-trivial mechanisms (parsers, DB batching, codecs, sandboxes), do not invent from scratch: research ready solutions and mature production designs broadly, then adapt the strongest approach to our stack and constraints." |
| "Verify every interface with a 3-8 line Caller Walkthrough showing happy and error paths." | "Hide complexity behind narrow seams so callers never track hidden step order, resource lifecycles, or internal store errors on success, failure, or cancellation." |
| "Compare 2-3 contrasting options on real types, stress-test the leader, and run a Deletion Test." | "On irreversible seams outside ADRs, do not stop at the first working design: contrast meaningfully different approaches and choose the simplest one that handles failure cleanly without speculative abstractions." |
| "Verify concurrency with a 4-step witness (`Step 1 -> Interrupt -> Actor 2 -> Outcome`)." | "Reason through concurrent interleavings and mid-flight cancellation (before and after writes, competing actors, reordering) so invariants hold at every point." |
| "Format every structural review finding strictly as `delete \| collapse \| bind \| delegate <item>`." | "Every finding must be concrete and falsifiable: location, concrete failure scenario or counterexample, and the minimal fix." |
| "Ask 1-3 focused questions per step after reading files A, B, and C in order." | "Gather every verifiable fact from the repo yourself first; ask concise questions only for genuine ambiguities, paired with a strong default recommendation and trade-off." |
| "Strictly follow Red -> Green -> Refactor for every single invariant." | "Deliver small vertical slices backed by real local engines and falsifiable behavioral tests; pick test-first or tracer-bullet-first to fit the task (reproduce bugs with a failing test first)." |

## Separating bloated repo docs into 4 clean layers

When one file mixes coding taste, repo paths, Git commands, security specs, and roadmap scope, split along single-owner boundaries:

1. **Code and Design Craft (`CODING-STANDARDS.md`)**: universal principles (value hierarchy, modularity, types/errors/contracts, control flow and runtime bounds, dependency discipline, testability and comments). Zero Git/worktree commands, zero machine limits, zero agent reporting rules, zero duplicated security canons.
2. **Stack Architecture Maps (`standards/<stack>.md`, matklad `ARCHITECTURE.md` style)**: where shared types, contracts, and layers live in a specific repo; placement rules ("where new X goes"); inviolable dependency walls; 4-5 non-obvious stack conventions; pointers to live linter/CI configs as environment SSOT.
3. **Operational Workflow (`WORKFLOW.md`)**: agent authority and blast-radius policies, secret handling, untrusted-data boundaries, reporting norms, review gates, workstation/CI budgets, and Git/worktree hygiene.
4. **Scope Filter (`ENGINEERING-PRINCIPLES.md`)**: what belongs in the current stage versus deferred until measurable triggers.

Keep `AGENTS.md` / `CLAUDE.md` as a thin always-loaded router pointing into those four layers plus repo-critical invariants.

## Audit verdict bar

When auditing an instruction set without editing:

- Ground every finding in a real failure mode (context bloat, genre bleed, choreography narrowing exploration, stale cache contradicting live code, vague completion criteria, or bare negation).
- Treat "zero critical issues" as a valid outcome; never manufacture cosmetic edits to look thorough.
- Present findings with exact `file:line`, why it hurts agent behavior, and the concise intent-first replacement.
