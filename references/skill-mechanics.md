# Skill Mechanics

Skill-specific packaging rules extending [`SKILL.md`](../SKILL.md): frontmatter, invocation mode, splitting by invocation, router skills, and subagent isolation.

## Invocation mode

Every skill trades **context load** against **cognitive load**:

- **Model-invoked** (default): omits `disable-model-invocation`. Its `description` sits in context every turn as a top-level context pointer so the agent can fire the skill autonomously and other skills can invoke it. Humans can still invoke it by name. Use model-invocation only when autonomous discovery or skill-to-skill reach earns its permanent context load.
- **User-invoked**: sets `disable-model-invocation: true` (and `policy.allow_implicit_invocation: false` when shipping `agents/openai.yaml`). Strips the description from the agent's context: zero context load, paid in human cognitive load. Make the `description` a one-line human summary without trigger lists.

If two user-invoked skills share reference material, neither can invoke the other. Move the shared reference to a plain file outside the skill system and link it from both.

## Frontmatter and context pointer craft

- `name`: lowercase kebab-case matching the folder name (`^[a-z0-9]+(?:-[a-z0-9]+)*$`).
- `description` (model-invoked): front-load the leading concept, state what the skill covers, and list one concrete trigger per distinct branch. Drop synonyms and boilerplate that the body already carries.
- Keep `SKILL.md` focused on what every branch needs; push branch-specific reference into sibling `references/*.md` files reached via sharp pointers at the top of `SKILL.md`.

## Splitting by invocation and sequence

Split a skill only when the boundary earns the extra load:

- **By invocation**: extract a separate model-invoked skill when a distinct leading word should trigger it independently, or when multiple skills need to reach it.
- **By sequence**: split a multi-stage workflow when visible post-completion steps cause the agent to rush the current stage. Splitting works only across a real context boundary (a handoff file or a fresh subagent).

## Router skills

When user-invoked skills grow beyond what a human comfortably remembers, add one user-invoked **router skill** that maps each skill to when to reach for it. Keep the router synced whenever a skill is added, renamed, or retired: a stale router misroutes the human. A router only recommends; it cannot fire user-invoked skills on its own.

## Fresh-context subagents

When a skill dispatches a review, verification, or isolated research subagent, state explicitly to start it with a **fresh context window**. Harnesses that fork the parent conversation by default leak the author's reasoning into the reviewer, defeating independence.
