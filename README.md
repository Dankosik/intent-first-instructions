# intent-first-instructions

An open-source AI agent skill for designing, writing, and auditing **intent-first** instructions: `AGENTS.md`, `CLAUDE.md`, `SKILL.md`, coding standards, workflow playbooks, and subagent briefs.

Built on the structural instruction-writing philosophy of Matt Pocock's [`writing-for-agents`](https://github.com/mattpocock/skills) and extended with an explicit **Intent over Choreography** mental model: set the engineering bar, communicate clear intent, enforce real guardrails, and stop micromanaging how strong models think.

## Core mental model

Most bloated agent instructions fail in two ways: they drown attention in textbook no-ops and stale config caches, or they lock frontier models into rigid cognitive checklists ("compare 2-3 options", "write 3-8 lines", "follow steps A -> B -> C") that shrink exploration instead of raising quality.

This skill unifies seven levers into one compact reference:

1. **Intent over choreography**: keep strict **guardrails** for real boundaries (security, data loss, wire contracts, hardware limits, tool quirks) and rewrite cognitive **choreography** into intent + quality bar.
2. **Context pointers & the two loads**: trade **context load** (always-loaded tokens) against **cognitive load** (human memory) deliberately; sharpen pointer wording before inlining content.
3. **Information hierarchy & progressive disclosure**: keep universal rules in-file, push branch-specific reference behind context pointers, co-locate concepts, and kill sprawl.
4. **Completion criteria (clarity + demand)**: checkable, high-demand outcomes pull deeper legwork than rigid recipes.
5. **Leading words & positive framing**: recruit strong pretrained concepts in one token and state the target behavior instead of steering by bare negation.
6. **Genre separation & mechanical-first ratchets**: separate code craft, repo placement maps, operational workflows, and scope filters; move every deterministic check to linters and CI.
7. **Ruthless pruning**: single source of truth, environment as truth (never cache `package.json` / `Cargo.toml` / `justfile`), zero sediment, and model-relative no-op deletion.

## Quick start

Install globally via [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add Dankosik/intent-first-instructions -g
```

Or clone and symlink into your local agent skill directories:

```bash
git clone https://github.com/Dankosik/intent-first-instructions ~/.agents/skills/intent-first-instructions
```

Once installed, `intent-first-instructions` is **model-invoked**: it activates automatically when you create, refactor, or audit `AGENTS.md`, `CLAUDE.md`, `SKILL.md`, engineering standards, or agent workflow docs. You can also call it explicitly:

```text
Use intent-first-instructions to audit our AGENTS.md and CODING-STANDARDS.md:
find where we micromanage the model's path instead of stating intent, and separate
code craft from operational workflow.
```

## What's inside

- [`SKILL.md`](SKILL.md): core model-invoked reference (the 7 levers and completion criteria).
- [`references/skill-mechanics.md`](references/skill-mechanics.md): disclosed reference for skill packaging, model- vs user-invocation, splitting, router skills, and fresh-context subagents.
- [`references/refactoring-and-audits.md`](references/refactoring-and-audits.md): disclosed reference with the Guardrail-vs-Choreography litmus test, before/after rewrites, and the 4-layer repo standards architecture.

## Credits and inspiration

- Structural levers (`context pointers`, `the two loads`, `information hierarchy`, `progressive disclosure`, `completion criteria`, `leading words`, `model-relative no-ops`, and `skill mechanics`) are heavily inspired by Matt Pocock's [`mattpocock/skills`](https://github.com/mattpocock/skills) (`writing-for-agents`).
- The 4-layer documentation split draws on Google (`Style Guides` vs `eng-practices`), TigerBeetle (`TIGER_STYLE.md`), Microsoft (`Pragmatic Rust Guidelines`), and matklad (`ARCHITECTURE.md`).

## License

[MIT](LICENSE)
