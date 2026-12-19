---
name: intent-first-instructions
description: >-
  Write, revise, or audit prompts, metaprompts, agent briefs, skills, AGENTS.md,
  CLAUDE.md, and agent-facing standards or workflows. Preserve the user's intent
  and give the executor room to choose how to achieve it.
---

# Intent-first instructions

Write for the model that will receive the instruction. Give it the human context that changes its decisions and the freedom to solve the problem. Keep the requested scope. Writing a prompt, auditing it and executing it are different tasks.

- For audits, rewrites, hard-rule triage, and model-upgrade pruning, use [Refactoring and audits](references/refactoring-and-audits.md).
- For skill packaging, invocation and splitting, use [Skill mechanics](references/skill-mechanics.md).

## What does the person need?

Identify the result someone will use and the decision or experience it should enable. A short reason is valuable when it helps the executor choose between plausible answers. Keep the user's priorities when goals compete. Preserve requirements as requirements, preferences as preferences and examples as illustrations.

Use the context the executor will actually have. Include decisive facts it cannot recover. Point to accessible sources for facts that can change. If a missing decision would change what counts as success or what the executor may do, ask the owner or leave that decision explicitly open. Leave routine implementation choices to the executor.

For a metaprompt, keep the author's job distinct from the eventual executor's. Make clear what the author should produce, which choices come from each new input, and what must hold across uses. Carry the necessary context into the generated prompt so it works outside this conversation.

## What must stay fixed?

Ask what changes for the user if the executor takes another path. A process, interaction style, intermediate artifact, or exact format can itself be part of the result. Preserve it when someone relies on it. Protect permissions, safety, compatibility and required evidence even when the model would usually respect them.

Remove prescriptions that only steer the model's internal work. Recover the reason for them where it matters. Every new obligation needs a basis in the request, an applicable rule or a real dependency. A rewrite grants no new authority.

Test your own additions too. Would the user reject an otherwise excellent answer for omitting your favorite metric, evidence format or extra deliverable? If they would accept it, leave that choice to the executor. Describe the decision the evidence must support.

## What would count as success?

Imagine an answer that follows the words but disappoints the user. Close the gap by naming the consequential difference. For instance, a backup can finish successfully while the data remains impossible to restore. If recovery is the goal, say what must be recoverable and leave the mechanism open.

Use observable checks for concrete requirements and judgment grounded in the audience's needs for qualitative work. A proxy or an invented quota can reward the wrong result. When evidence might be missing, distinguish what can be concluded from what remains unknown. When an executor works autonomously, say what to do if a check looks wrong or a dependency is unreachable so it reports the block instead of working around it.

## How much context earns its place?

Prefer precise shared terms and positive descriptions of the desired behavior. State explicit limits in plain language alongside why they hold; emphatic all-caps often over-triggers outside the intended case. Cut generic advice and code-derivable summaries when removing them leaves decisions unchanged.

In reusable documents, keep shared rules near their rationale. Give each rule one owner. Put branch-specific material behind a pointer that names when to consult it. Use the same distinctive terms in the pointer and the task. Balance what the agent must load with what the human must remember to invoke.

## Done when

A capable executor with just the intended inputs can recognize an acceptable outcome and its boundaries. A different valid approach still fits. Use these tests to guide the writing. The finished prompt can be a single sentence.
