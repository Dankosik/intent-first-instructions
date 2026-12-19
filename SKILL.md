---
name: intent-first-instructions
description: >-
  Write, revise, or audit intent-first prompts, metaprompts, skills,
  AGENTS.md/CLAUDE.md, subagent briefs, and review or autonomous-loop
  instructions.
---

# Intent-first instructions

Write for the model that will receive the instruction. Give it the human context that changes its decisions and leave the path open unless someone relies on it. Keep the requested scope: writing an instruction, auditing it, and executing it are different tasks.

Read a reference only when the task enters that branch:

- Auditing, rewriting, pruning for a newer model, or running replay checks → [Audits and pruning](references/audits-and-pruning.md)
- Designing `AGENTS.md`/`CLAUDE.md`, mechanical enforcement, autonomous verification/review loops, or multi-agent boundaries → [Repo guidance and loops](references/repo-and-loops.md)
- Packaging, invoking, splitting, routing, or trigger-testing a skill → [Skill mechanics](references/skill-mechanics.md)

## What does the person need?

Identify the result someone will use and the decision or experience it should enable. Include a rationale when it resolves competing priorities or shows where a rule stops applying. Preserve requirements as requirements, preferences as preferences, and examples as illustrations.

Write for the context the executor will actually have. Include decisive facts it cannot recover, and point to accessible sources for facts that change. In interactive instructions, have the executor look up environment facts itself and ask the human only for decisions or priorities. If a missing decision would change what counts as success or what the executor may do, ask the owner or leave that decision explicitly open.

For a metaprompt, keep the author's job distinct from the eventual executor's. Make clear what the author produces, which choices come from each new input, and what must hold across uses. Carry the necessary context into the generated prompt so it works outside this conversation.

## What must stay fixed?

Ask what changes for the user if the executor takes another path. A process, interaction style, intermediate artifact, or exact format can itself be part of the result; preserve it when someone relies on it. Protect permissions, safety, compatibility, and required evidence even when the model would usually respect them.

Remove prescriptions that only steer internal reasoning or method, recovering their underlying reason where it matters. Every new obligation needs a basis in the request, an applicable rule, or a real dependency. A rewrite grants no new authority.

Test your own additions too. Would the user reject an otherwise strong answer for omitting your favorite metric, evidence format, or extra deliverable? If they would accept it, leave that choice open and describe the decision the evidence must support. Avoid arbitrary caps on interactive questions or finding length: they truncate signal instead of improving quality.

## What would count as success?

Imagine an answer that follows the words but disappoints the user, and close that gap by naming the consequential difference. A backup can finish successfully while the data remains impossible to restore; if recovery is the goal, state what must be recoverable rather than prescribing the mechanism.

Shape completion criteria with two levers:

- **Clarity** (binary done vs not-done) defends against **premature completion**, where visible later steps pull the executor to rush the current one. Sharpen the bound first; split across a context boundary only if an irreducibly fuzzy step still gets rushed.
- **Demand** pulls thorough **legwork** without scripting steps ("every modified invariant verified" instead of "check the changes"). Demand binds flat reference too ("every rule checked; every gap reported").

Prefer observable checks for concrete requirements and audience-grounded judgment for qualitative work; avoid proxies and invented quotas. Distinguish what evidence establishes from what remains unknown. For autonomous work, state what to do when a check looks wrong or a dependency is unreachable so the executor stops and reports instead of working around it.

## How much context earns its place?

- **Leading words:** collapse repeated explanations into one compact, pretrained concept (`tight`, `red`, `seam`, `falsifiable`) that recruits strong priors in a single token. Repeat the same token in the pointer and the body so invocation and execution stay linked. When a weak word ("be thorough") fails to beat the model's default, replace it with a sharper word rather than adding prose.
- **Positive target:** state the desired behavior so the forbidden one is never dragged into context. Keep prohibitions for hard limits that cannot be phrased positively; state them in plain language with their rationale and positive replacement instead of all-caps emphasis, which over-triggers outside the intended case.
- **Environment as truth:** treat any restatement of local files, scripts, layout, or `--help` output as a **cache**. Cache only what is expensive to discover or absent from the environment (unwritten conventions, trade-offs, gotchas).
- **No-op test:** if removing a sentence leaves the target model's behavior unchanged relative to its default, delete the whole sentence rather than trimming words.
- **Information hierarchy & two loads:** give each rule one owner with **co-location** of definition, caveats, and exceptions. Put multi-way branches in lists or tables, and push branch-specific reference behind a **context pointer** naming when to consult it (sharpen a weak pointer before inlining). Trade **context load** (always-loaded tokens) deliberately against **cognitive load** (human memory — the price of human agency, spent where human judgment matters).

## Done when

A capable executor with just the intended inputs can recognize an acceptable outcome and its boundaries, while another valid approach still fits. Nothing is stated twice, no-op lines and cheap environment caches are gone, and branch-specific reference sits behind sharp context pointers. The finished prompt can be a single sentence.
