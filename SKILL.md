---
name: intent-first-instructions
description: >-
  Write, prune, or audit instructions for LLMs and agents: prompts,
  metaprompts, skills, AGENTS.md/CLAUDE.md, and agent or review briefs.
  Use when turning notes into a prompt or diagnosing why an agent doc misbehaves.
---

# Intent-first instructions

You write for a reader that has already read everything. Explanation is waste; precision and deletion are the work.

Give the executor the human context that changes its decisions. Pin the outcome, hard boundaries, and any *process* someone relies on or that breaks a bad model default; leave other paths open. Lead each instruction with its **defining constraint** as a plain declarative sentence (never a labelled aside like "The defining constraint:"). Writing, auditing, and executing an instruction are separate tasks.

Read a reference when the task enters that branch:

- Auditing, refactoring, diagnosing failures, model-upgrade pruning, or replay checks → [Audits and pruning](references/audits-and-pruning.md) *(read before inspecting the target doc: it supplies the diagnostic yardstick)*
- `AGENTS.md`/`CLAUDE.md`, `CODING_STANDARDS.md`, repo glossaries/ADRs, or hard-rule triage → [Repo guidance](references/repo-guidance.md)
- Multi-step workflows, HITL/AFK modes, metaprompts, phase boundaries, subagent/durable briefs, or review loops → [Workflows and briefs](references/workflows-and-briefs.md)
- Packaging a skill (frontmatter, invocation mode, inter-skill calls, routers, or trigger evals) → [Skill mechanics](references/skill-mechanics.md)

## Intent and boundaries

Separate the needed outcome from suggested methods and illustrations; keep requirements, preferences, and examples distinct.

- *Note:* "I want to know whether shoppers choose a product sooner. Maybe compare average response times before and after."
- *Instruction:* "Use the before-and-after data to assess whether shoppers can choose a product sooner. Distinguish what the events establish from what remains unknown." *(In a streaming UI, the first usable product appears before the full response finishes; locking the metric would measure the wrong thing.)*

Ask what breaks if the executor takes another path. Keep relied-upon formats, artifacts, or interaction styles; drop prescriptions that only steer internal reasoning, keeping rationale where priorities collide or a rule stops applying.

Supply decisive facts the executor cannot recover, and ask or leave open any missing decision that changes success or authority. Ground every obligation in the request, an applicable rule, or a real dependency; a rewrite grants no new authority.

Steer in plain language rather than adding CLI mode flags (`--verify`), arbitrary length/question caps, or synthetic self-ratings (confidence scores, impact tags).

Test every draft in **both directions**: could a conforming answer still disappoint the user, or would the user reject a strong answer for omitting your extra format, metric, or deliverable? (Examples in [Audits and pruning](references/audits-and-pruning.md#check-both-directions).)

When drafting from a completed session, treat the run as evidence, not a template: strip session-specific paths and one-off examples, and generalize for the task class.

## The two loads

Every document, rule, or pointer spends one of two budgets:

- **Context load**: always-loaded tokens (`AGENTS.md`, model-invoked skill descriptions) paying attention every turn whether or not they apply.
- **Cognitive load**: human memory of what exists and when to reach for it — the price of human agency, spent where judgment matters and removed where it does not.

A **context pointer** trades full context load for one pointer line; unpointed material rides entirely on cognitive load. Use this trade to decide whether to inline, disclose, split, or make a skill user-invoked.

## Information hierarchy and context pointers

Place each piece on the lowest tier that still delivers it (a flat peer-set of reference rules is valid on its own; number steps only when order matters):

1. **In-file step**: ordered actions the executor performs.
2. **In-file reference**: rules or definitions consulted on every run.
3. **Disclosed reference**: separate files behind a **context pointer**, loaded only when that branch fires.

**Progressive disclosure** is a variance lever, not just token savings: in-file reference that belongs behind a pointer buries primary steps and turns attending to them into a coin-flip. Inline what every branch needs, disclose branch-only material, and load reference *eagerly* when it supplies the yardstick for what the executor is about to inspect.

- **Single source of truth** prevents **duplication** (one meaning in two places drifts and inflates its rank): give every fact one home and link from elsewhere.
- **Co-location** prevents **scattering**: keep a concept's definition, rules, and caveats under one heading so it reads like documentation for the agent.
- **Scannable branches**: put multi-way choices in a table or list, never a paragraph.
- **Sprawl** (every line live and unique, yet length thins attention): cure by disclosing reference or splitting by branch or sequence.

A **context pointer**'s *wording*, not its target, determines how reliably it fires:

- Front-load the **leading word**.
- List one trigger per distinct branch; collapse synonyms.
- Cut identity the linked body already carries.
- When a required target is skipped across runs, sharpen the trigger wording first; inline only if sharpening fails.

## Completion criteria and sequence boundaries

Name the consequential difference a conforming-yet-disappointing answer would miss. A backup can finish cleanly while remaining impossible to restore; specify recoverability instead of scripting the tool.

Two levers shape every completion criterion:

- **Clarity** (binary done vs not-done) resists **premature completion**, where visible later steps pull attention toward *being done*.
- **Demand** pulls thorough **legwork** without scripting steps ("every modified invariant verified" instead of "check the changes"). Demand binds flat reference too ("every rule checked; every gap reported").

Defend against premature completion in order: sharpen the bound first; if an irreducibly fuzzy step is still rushed, **split by sequence** across a real context boundary (a handoff file or a fresh subagent) so later steps leave the window (an inline call clears nothing).

Use observable checks for concrete requirements and external **"it's working if"** tells (verifiable from output or trace without opening the instruction) for qualitative work, skipping proxies and invented quotas.

## Leading words, vocabulary, and positive targets

- **Leading words**: collapse repeated explanations into one compact pretrained concept (`tight`, `red`, `seam`, `tracer bullet`, `falsifiable`) that recruits priors in one token; reach for an existing word before coining one. Repeat the same token in pointer (*invocation*) and body (*execution*). Collapse restatements ("fast, deterministic, low-overhead" → *tight*; "a loop you believe in" → *red*), and upgrade weak words ("be thorough" → "relentless", "exhaustive") rather than adding prose.
- **Active vocabulary**: for complex instructions prone to synonym drift or pretraining misconceptions, add a short glossary pairing each canonical term with `_Avoid_` synonyms and `Rejected framings`.
- **Positive targets and tells**: bare prohibitions drag the forbidden behavior into context ("don't think of an elephant"), where the activated concept overruns the weak negation. State the desired behavior ("write one-line comments") so the banned one stays unspoken. Reserve prohibitions for hard limits that cannot be phrased positively (plain language, no all-caps, paired with rationale and target). Use named anti-patterns only as self-checks with an observable **tell** and replacement ("The tell: ... → do X"; "If you catch yourself doing X before Y, stop").

## Pruning and done when

Apply three default cuts before shipping any instruction:

- **No-op** (model-relative, not reader-relative): delete any whole sentence whose removal leaves the target model's behavior unchanged relative to its default. **Protected exception:** keep explicit permission, safety, compatibility, and required-evidence boundaries even when the current model usually obeys them.
- **Cache** (environment as truth): delete restatements of local files, scripts, directory layout, or `--help` output; keep only what is absent from or expensive to discover in the environment (unwritten conventions, trade-offs, gotchas).
- **Sediment**: delete obsolete rules in place instead of marking them `DEPRECATED`; version control keeps history.

Before delivering, run three sentence-by-sentence passes: (1) cut **no-ops** and upgrade weak **leading words**; (2) collapse restatements, drop cheap **caches**, fix **duplication**/**scattering**, and disclose branch material behind sharp **context pointers**; (3) drop ungrounded obligations and check **both directions**.

**Done when:**

- **Written or revised instruction:** a capable executor with only the intended inputs meets the goal and its boundaries while another valid path still fits; nothing is stated twice; the revision gets shorter as it gets sharper. A finished prompt can be one sentence.
- **Audit:** every finding links an exact passage to a concrete failure mode and the smallest fix (no change is a valid verdict).
