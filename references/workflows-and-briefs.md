# Workflows, context boundaries, and briefs

Design multi-step workflows, metaprompts, subagent briefs, and autonomous loops around explicit interaction modes, clean phase boundaries, and independent verification.

## Interaction modes

State the interaction mode explicitly so the executor neither stalls unattended nor makes unilateral user decisions:

| Mode | Contract | Key boundary |
| --- | --- | --- |
| **HITL** (human in the loop) | Interactive decisions made with the human. | Separate **facts** (the executor looks up from the environment) from **decisions** (the human makes). Never stand in for the human; push legwork before checkpoints so the human sees a decision-ready brief rather than raw output. |
| **AFK** (autonomous) | Unattended execution with no live steering. | Never block on a human. State what happens when a check looks wrong or a dependency is unreachable so the executor stops and reports instead of working around it. Non-blocking checkpoints say explicitly to proceed if the user is away. |
| **Synthesis** | Turn already-settled context into an artifact. | State explicitly not to re-interview the user; synthesize what is already known and surface only genuine gaps. |

For open-ended design interviews (one HITL style, not every dialogue), working the **decision frontier** (asking only questions whose prerequisites are settled) with a recommended answer worded so "yes" accepts it keeps rounds short without imposing arbitrary question caps.

## Metaprompts

Keep the prompt author's job distinct from the eventual executor's. Specify what the author produces, which choices come from each new input, and what must hold across uses. Carry the necessary context into the generated prompt so it works outside this conversation.

## Phase boundaries and context transitions

Make context transitions **at phase boundaries** (between discovery, spec, implementation, review), never mid-phase where compaction breaks the thread.

Every move away from the current session turns a **primary source** (full session reasoning) into a lossy **secondary source** (a summary). Evaluate options in order from cheapest and least-lossy to most-lossy; the first **yes** wins:

| Order | Move | Use when | Risk if misused |
| --- | --- | --- | --- |
| 1 | **Continue** | The next phase needs verbatim reasoning as a primary source (e.g., discovery → spec) and enough sharp reasoning budget (**smart zone**) remains. | Pushing past the smart zone degrades reasoning. |
| 2 | **Clear / reset** | Everything in the current window is disposable for the next task. | One-way loss of the *why* if the context was still relevant. |
| 3 | **Handoff file** | Something must **travel**: switching harness, moving to another directory/repo, passing to a colleague, or forking a mid-phase side task. | Lossy indirection when nothing travels. |
| 4 | **Fresh subagent** | Task is tightly scoped for AFK work, needs independence (review, verification, isolated research), or requires sequence splitting. | Inheriting parent reasoning if the harness forks by default. |
| 5 | **Compact** | Relevant context, same harness/workspace, human still in the loop, and the smart zone is nearly full. Pass a focus instruction for the next phase. | Defaulting here first causes confident errors on flattened decisions. |

Whenever an instruction dispatches a subagent for isolation, verification, or review, instruct it explicitly to start with a **fresh context window** (some harnesses fork parent context by default).

## Live briefs, durable briefs, and handoffs

- **Live subagent briefs:** pass sparse **context pointers** (spec, ticket, diff command, commits, files) and inline only rules the subagent cannot otherwise access.
- **Durable async briefs** (queued tickets, specs, agent-ready issues): choose **durability over precision**. Anchor on behavioral contracts, public interfaces, types/config shapes, current vs desired behavior, independently testable acceptance criteria, and explicit `Out of scope`, omitting volatile file paths and line numbers. Inline a trimmed snippet (state machine, schema, type shape) only when it pins a decision more precisely than prose can.
- **Handoff documents:** timestamp when claims were true, link existing artifacts instead of duplicating them, name suggested skills for the next session, redact secrets, and instruct the next executor to verify live repository or tracker state before acting.
- **Harness responsibility:** leave harness-level bugs and controls (such as subagent recursion depth limits) to the harness rather than repeating advisory prose guards across instructions.

## Autonomous verification and review loops

When instructions govern unattended or multi-round loops, close the failure modes a human in the loop would catch casually.

### Verification

- Verify concrete behavior against an **independent source of truth** (known-good fixtures, specs, contracts, end-to-end/property/differential checks) rather than tautological assertions (recomputing expectations the same way as the code) or boundary mocks that drift from real dependencies.
- Pair automated checks with a real-run check (including a case that must fail) when runtime behavior matters.
- Ground factual and diagnostic claims in **primary sources** (live code, official specs, reproduced runs, URLs opened in the current session) rather than secondary summaries or memory.
- Cap automated **retry loops** so an unpassable check stops and reports instead of looping indefinitely.

### Review instructions

- Define what counts as a real failure and require exact-source (e.g., file-and-line) evidence.
- State each custom rule as an invariant plus an explicit **safe path** described by outcome, not volatile function names.
- Skip generated and CI-checked artifacts so review focuses on judgment.
- Separate independent evaluation axes (for example, Standards vs Spec) into separate passes or fresh subagents, and **keep their reports separate during aggregation** rather than merging or reranking findings across axes so one axis cannot mask the other.
- State precedence explicitly when pairing repo rules with a general heuristic baseline: **documented repo standards override the baseline**, and hard violations stay distinct from judgment calls.
- **Fail fast before parallel fan-out:** validate inputs, references, and non-empty scope in the orchestrator before spawning parallel reviewer subagents.
- Cap nits and **review rounds** so an autonomous fix loop terminates cleanly, keeping real findings uncapped so large diffs never drop issues.
- Verify new review rules against three cases: a real violation, a safe counterexample, and an unrelated diff.
- Load review rules from the protected default branch whenever the review gates merges.
