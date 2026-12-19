---
name: intent-first-instructions
description: >-
  Write, revise, or audit prompts, metaprompts, skills, AGENTS.md/CLAUDE.md,
  and subagent or review instructions. Use when turning notes into a prompt,
  pruning or fixing an agent doc, designing a skill, or diagnosing instruction
  failures.
---

# Intent-first instructions

Give the executor the human context that changes its decisions, make its *process* predictable rather than scripting its output, and leave the implementation path open unless someone relies on it. Lead each instruction with its **defining constraint**: the rule that breaks the model's obvious default. Keep the requested scope: writing an instruction, auditing it, and executing it are separate tasks.

Read a reference when the task enters that branch:

- Auditing, rewriting an existing instruction, diagnosing failures, pruning for a newer model, or running replay checks → [Audits and pruning](references/audits-and-pruning.md) *(read before inspecting the target doc: it supplies the diagnostic yardstick)*
- Designing `AGENTS.md`/`CLAUDE.md`, durable specs or agent briefs, subagent/handoff context boundaries, hard-rule triage, or autonomous verification/review loops → [Repo guidance and loops](references/repo-and-loops.md)
- Packaging a skill (frontmatter, invocation mode, inter-skill calls, router skills, or trigger evals) → [Skill mechanics](references/skill-mechanics.md)

## Intent, constraints, and scope

Identify the result someone will use and the decision or experience it enables. Include rationale when it resolves competing priorities or marks where a rule stops applying. Preserve requirements as requirements, preferences as preferences, and examples as illustrations.

Write for the context the executor will actually have: include decisive facts it cannot recover, and leave volatile or discoverable facts to live inspection instead of copying them into a **cache**. If a missing decision would change what counts as success or what the executor may do, ask the owner or leave that decision explicitly open. In interactive or human-in-the-loop instructions:

- Separate **facts** (the executor looks up from the environment) from **decisions** (the human makes).
- Work the **decision frontier** (ask only questions whose prerequisites are settled), attach a recommended answer worded so "yes" accepts it, and **push checkpoints right** so the executor finishes available legwork before presenting a decision-ready brief rather than raw output.
- Rely on natural-language steering rather than arbitrary question/length caps, CLI-style mode flags (`--verify`), or synthetic self-ratings (confidence scores, impact tags) that add reading load without outperforming the recommendation itself.

For a metaprompt, keep the author's job distinct from the eventual executor's. Specify what the author produces, which choices come from each new input, and what must hold across uses. Carry the necessary context into the generated prompt so it works outside this conversation.

Ask what changes for the user if the executor takes another path. Preserve a process, interaction style, intermediate artifact, or exact format whenever someone relies on it. Remove prescriptions that only steer internal reasoning or method, recovering their underlying reason where it matters. Ground every obligation in the request, an applicable rule, or a real dependency; a rewrite grants no new authority.

Protect permissions, safety, compatibility, and required evidence explicitly even when the target model usually respects them; these hard boundaries are exempt from **no-op** deletion. Test rewrites and your own additions in **both directions**: could a conforming answer still disappoint the user, and would the user reject an otherwise strong answer for omitting your chosen metric, format, or extra deliverable? Leave accepted variations open and describe the decision the evidence must support (examples in [Audits and pruning](references/audits-and-pruning.md#check-both-directions)).

When drafting an instruction right after completing a task, treat the run as evidence rather than a template: strip session-specific paths, files, and one-off examples, and generalize for the class of task.

## Completion criteria and sequence boundaries

Imagine an answer that follows the words yet disappoints the user, and close that gap by naming the consequential difference. A backup can finish cleanly while data remains impossible to restore; state what must be recoverable instead of scripting the mechanism.

Shape completion criteria with two levers:

- **Clarity** (binary done vs not-done) resists **premature completion**, where visible later steps pull attention toward *being done*.
- **Demand** pulls thorough **legwork** without scripting steps ("every modified invariant verified" instead of "check the changes"). Demand binds flat **reference** too ("every rule checked; every gap reported"), giving an all-reference document an exhaustiveness bar.

Defend against premature completion in order: sharpen the bound first; if an irreducibly fuzzy step still gets rushed, **split by sequence** across a real context boundary (a handoff file or a fresh subagent) so later steps leave the window (an inline call keeps them in context and clears nothing).

Prefer observable checks for concrete requirements and external **"it's working if"** tells (checkable from the output or trace without opening the instruction) for qualitative work, skipping proxies and invented quotas. Distinguish what evidence establishes from what remains unknown. For autonomous work, state what happens when a check looks wrong or a dependency is unreachable so the executor stops and reports instead of working around it.

## Information hierarchy and context pointers

Documents combine two content types freely: **steps** (ordered actions) and **reference** (rules, definitions, facts consulted on demand). A flat peer-set of reference rules is valid on its own; use numbered steps only when order matters. Place each piece on the lowest tier that still delivers it:

1. **In-file step** — ordered actions the executor performs.
2. **In-file reference** — rules or definitions consulted on every run.
3. **Disclosed reference** — separate files behind a **context pointer**, loaded only when that branch fires.

**Progressive disclosure** is a variance lever, not just a token optimization: in-file reference that belongs behind a pointer buries primary steps and turns attending to them into a coin-flip. Inline what every branch needs, disclose what only some branches reach, and load reference *eagerly* when it supplies the evaluation yardstick for what the executor is about to read (such as coding standards before reading a diff).

Give each rule one authoritative owner (**single source of truth** prevents **duplication** and drift) and keep a concept's definition, rules, and exceptions under one heading (**co-location** prevents **scattering**). Put multi-way choices in lists or tables so the reader scans straight to the matching row.

A **context pointer** (a skill description, an `AGENTS.md` line, a link to a sibling doc) names out-of-context material and states when to load it. Its *wording*, not its target, determines how reliably it fires:

- Front-load the **leading word**.
- List **one trigger per distinct branch**; collapse synonyms.
- Cut identity the linked body already carries.
- When a must-have target is skipped across runs, sharpen the pointer's trigger wording first; inline only if sharpening fails.

Every document and pointer trades **context load** (always-loaded tokens spending attention every turn) against **cognitive load** (human memory of what exists and when to reach for it — the price of human agency, spent where human judgment matters and removed where it does not).

**Environment as truth:** treat any restatement of local files, scripts, directory layout, or `--help` output as a **cache**. Cache only what is expensive to discover or absent from the environment (unwritten conventions, trade-offs, gotchas); leave cheap lookups to live inspection.

## Leading words and positive targets

**Leading words:** collapse repeated explanations into one compact concept already in pretraining (`tight`, `red`, `seam`, `tracer bullet`, `falsifiable`) that recruits rich priors in a single token. Coining a term works when defined cleanly, but a made-up word recruits no priors and costs definition tokens; reach for an existing pretrained concept first. Repeat the same token in both pointer (*invocation*) and body (*execution*) so they stay linked. Hunt for restatements to collapse:

- "fast, deterministic, low-overhead" → `tight` (a *tight* loop)
- "a loop you believe in" → `red` (turns a fuzzy gate into a binary observable state)

When a weak word ("be thorough") fails to beat the model's default, replace it with a sharper word ("relentless", "exhaustive") rather than adding prose.

**Positive targets:** steering by prohibition drags the forbidden behavior into context ("don't think of an elephant"), where the strongly activated concept overruns the weak negation. State the desired behavior ("write one-line comments") so the forbidden one stays unspoken. Reserve prohibitions for hard limits that cannot be phrased positively; state them in plain language (skipping all-caps emphasis, which over-triggers outside the intended case) with their rationale and positive replacement.

## Review pass and done when

First drafts written by an LLM explain what the model already knows. Before delivering a drafted or revised instruction, run a dedicated pruning pass sentence by sentence:

1. **No-op pass:** delete every sentence whose removal leaves the target model's behavior unchanged relative to its default (keeping protected permission, safety, compatibility, and evidence boundaries intact). Delete whole failing sentences instead of trimming words.
2. **Refactor pass:** collapse repeated phrases into pretrained **leading words**, remove cheap environment **caches**, eliminate **duplication** and **scattering**, and move branch-only material behind sharp **context pointers**.
3. **Intent pass:** drop ungrounded obligations and check both directions against the user's goal.

**Done when:**

- **Written or revised instruction:** a capable executor with only the intended inputs can recognize an acceptable outcome and its boundaries while another valid approach still fits; nothing is stated twice; no-ops and cheap caches are gone; branch reference sits behind sharp context pointers. The finished prompt can be a single sentence.
- **Audit:** every finding links an exact passage to a concrete failure mode and the smallest correction (no change is a valid verdict).
