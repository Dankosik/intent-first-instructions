# intent-first-instructions

An open-source skill for writing, revising, and auditing prompts, metaprompts, agent briefs, skills, and repository instructions such as `AGENTS.md` and `CLAUDE.md`.

**Give the model the context it needs to understand what the human values, what success looks like, and what must remain true. Leave other decisions to the model.**

## How it works

People often express a goal, a suggested method, and an example in the same sentence. The skill helps an agent preserve the difference.

> “I want to know whether shoppers can choose a product sooner. Maybe compare average response times before and after the update.”

A prompt for the analyst could be this short.

> Use the before-and-after data to assess whether shoppers can choose a product sooner. Explain what the available events establish about that wait and what remains unknown.

The analyst can choose the right measure. In a streaming interface, the first usable product may appear while the rest of the response is still arriving.

The same principle applies to constraints. A reviewer's required output format may feed another tool. A tutor who asks one question at a time gives the learner space to answer. Keep those requirements when someone relies on them.

For a metaprompt, the skill helps distinguish what the author should produce, what changes with each input, and what the next model needs to know when it receives the generated prompt.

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

## What's inside

- [SKILL.md](SKILL.md) covers intent, constraints, HITL patterns, completion criteria (`clarity`, `demand`, sequence boundaries), information hierarchy, context pointers, leading words, positive targets, and the pruning review pass.
- [Audits and pruning](references/audits-and-pruning.md) covers intent-preserving rewrites, failure-mode diagnosis (including scattering and negation), behavior-first and model-drift pruning, and single-variable replay.
- [Repo guidance and loops](references/repo-and-loops.md) covers context-pressure placement, domain vocabulary and ADRs, hard-rule triage by irreversibility, autonomous verification/review loops, primary vs secondary context boundaries, and live vs durable briefs.
- [Skill mechanics](references/skill-mechanics.md) covers orchestrator vs discipline roles, frontmatter discovery and strict YAML checks, inter-skill dependencies, hard vs soft setup pointers, routing, and trigger evals.

## Credits and inspiration

Matt Pocock's [skills](https://github.com/mattpocock/skills) (especially [writing-for-agents](https://github.com/mattpocock/skills/blob/main/skills/productivity/writing-for-agents/SKILL.md)) informed the guidance on context pointers, progressive disclosure, completion criteria (`clarity` and `demand`), leading words, no-op pruning, context-pressure placement, and skill invocation conventions. Anthropic's [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/) informed the guidance on irreversibility-based hard-rule triage, model-drift pruning, and autonomous verification and review loops. The guidance on organizing repository documentation also draws on Google's engineering practices, TigerBeetle's Tiger Style, Microsoft's Pragmatic Rust Guidelines, and matklad's work on architecture documentation.

## License

[MIT](LICENSE)
