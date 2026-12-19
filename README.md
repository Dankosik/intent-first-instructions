# intent-first-instructions

An open-source skill for writing, revising, and auditing prompts, metaprompts, agent briefs, skills, and repository instructions such as `AGENTS.md` and `CLAUDE.md`.

**Give the model the human context that changes its decisions, keep what someone relies on, and delete everything the model already knows.**

## How it works

People often express a goal, a suggested method, and an example in the same sentence. The skill helps an agent preserve the difference.

> “I want to know whether shoppers can choose a product sooner. Maybe compare average response times before and after the update.”

A prompt for the analyst could be this short.

> Use the before-and-after data to assess whether shoppers can choose a product sooner. Explain what the available events establish about that wait and what remains unknown.

The analyst can choose the right measure. In a streaming interface, the first usable product may appear while the rest of the response is still arriving.

The same principle applies to constraints. A reviewer's required output format may feed another tool. A tutor who asks one question at a time gives the learner space to answer. Keep those requirements when someone relies on them, and keep a predictable process whenever it breaks a bad model default.

## When to reach for it

This skill is **model-invoked**: invoke it by name, or let the agent reach for it automatically when writing, revising, or auditing prompts, skills, `AGENTS.md`/`CLAUDE.md`, or agent briefs. Reach for it explicitly when turning rough notes into a reusable prompt, auditing why an instruction misbehaves, or pruning an existing doc after a model upgrade.

## Quick start

Install globally with the [skills CLI](https://github.com/vercel-labs/skills).

```bash
npx skills add Dankosik/intent-first-instructions -g
```

Or clone directly into your local skills directory.

```bash
git clone https://github.com/Dankosik/intent-first-instructions ~/.agents/skills/intent-first-instructions
```

Try an explicit request in your agent.

```text
Use intent-first-instructions to turn my notes into a reusable prompt for a
meeting assistant. I want to know who committed to what. A table might help.
Sometimes people suggest someone else take a task and nobody agrees to it.
```

## It's working if

- The instruction gets shorter as it gets sharper, without losing any real boundary.
- Another valid method still conforms whenever nobody relies on a specific method.
- Nothing is stated twice, in any form.
- Branch-only rules live behind context pointers instead of crowding the top file.

## What's inside

- [SKILL.md](SKILL.md) covers intent and boundaries, the two loads, information hierarchy and context pointers, completion criteria (`clarity`, `demand`, sequence boundaries), leading words, active vocabulary, positive targets, and the pruning pass.
- [Audits and pruning](references/audits-and-pruning.md) covers policy-change boundaries, bidirectional checks, symptom-first failure diagnosis, behavior-first pruning, scope discipline, and single-variable replay.
- [Repo guidance](references/repo-guidance.md) covers context-pressure placement, environment-first fixes, human vs agent docs, domain glossaries and ADRs, and hard-rule triage by irreversibility.
- [Workflows and briefs](references/workflows-and-briefs.md) covers HITL/AFK/synthesis modes, metaprompts, phase boundaries and context transitions, live vs durable briefs and handoffs, and autonomous verification and review loops.
- [Skill mechanics](references/skill-mechanics.md) covers invocation modes, frontmatter discovery and strict YAML validation, inter-skill dependencies, router skills, and trigger evals.

## Credits and inspiration

Matt Pocock's [skills](https://github.com/mattpocock/skills) (especially [writing-for-agents](https://github.com/mattpocock/skills/blob/main/skills/productivity/writing-for-agents/SKILL.md)) informed the guidance on the two loads, context pointers, progressive disclosure, completion criteria (`clarity` and `demand`), leading words, active vocabulary, no-op pruning, environment-first fixes, phase boundaries, context-pressure placement, and skill invocation conventions. Anthropic's [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/) informed the guidance on irreversibility-based hard-rule triage, model-drift pruning, and autonomous verification and review loops. The guidance on organizing repository documentation also draws on Google's engineering practices, TigerBeetle's Tiger Style, Microsoft's Pragmatic Rust Guidelines, and matklad's work on architecture documentation.

## License

[MIT](LICENSE)
