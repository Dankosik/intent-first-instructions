# Skill mechanics

Skill-specific packaging rules extending [`SKILL.md`](../SKILL.md): invocation mode, frontmatter discovery, inter-skill dependencies, splitting by invocation, router skills, and trigger evals.

## Invocation mode

Every skill trades **context load** against **cognitive load**:

- **Model-invoked** (default): omits `disable-model-invocation`. Its `description` sits in context every turn as a top-level **context pointer** so the agent can fire the skill autonomously and other skills can invoke it. Humans can still invoke it by name. Use model-invocation only when autonomous discovery or skill-to-skill reach earns its permanent context load.
- **User-invoked**: sets `disable-model-invocation: true` (and `policy.allow_implicit_invocation: false` when shipping `agents/openai.yaml`). Strips the description from the agent's context: zero context load, paid in human cognitive load. Make the `description` a one-line human summary without trigger lists.

If two user-invoked skills share reference material, neither can invoke the other. Move the shared reference to a plain file outside the skill system and link it from both.

## Frontmatter and discovery

- `name`: lowercase kebab-case matching the folder name (`^[a-z0-9]+(?:-[a-z0-9]+)*$`). Make the name self-descriptive: some harnesses omit descriptions from the default skill list and show only names and paths, so the name itself carries the leading concept (and root repository instructions may need a short routing table for autonomous discovery).
- `description` (model-invoked): front-load the leading concept, state what the skill covers, and list one concrete trigger per distinct branch. Keep it short (under ~300 characters) so harnesses that truncate long skill lists do not cut off the trigger. Drop synonyms and body identity.
- Keep `SKILL.md` focused on what every branch needs; push branch-specific reference into sibling `references/*.md` files reached via sharp context pointers at the top of `SKILL.md`.

## Inter-skill dependencies and portability

- **Operative invocation:** when a step requires another model-invoked skill, explicitly instruct the agent to invoke the skill tool with that skill's name (without harness-specific `/` trigger syntax). If a step needs two skills, state two separate calls.
- **User-invoked preconditions:** no skill can fire a user-invoked skill. When a user-invoked skill is a precondition, instruct the agent to tell the user to run it.
- **Hard vs soft dependencies:** include an explicit setup or precondition pointer only for **hard dependencies** where missing config makes output wrong. For **soft dependencies** that degrade gracefully, use a light passive reference instead of cargo-culting setup reminders into every skill.
- **Harness neutrality:** keep shared skills free of harness-specific UI tools (for example, a particular host's question picker); per-user tool preferences belong in the user's own `AGENTS.md`/`CLAUDE.md`.

## Splitting by invocation and router skills

- **Splitting by invocation:** extract a separate model-invoked skill only when a distinct **leading word** should trigger it independently, or when multiple skills need to reach it. (For splitting multi-stage workflows against premature completion, see [Repo guidance and loops](repo-and-loops.md#subagents-and-sequence-boundaries).)
- **Router skills:** when user-invoked skills grow beyond what a human comfortably remembers, add one user-invoked **router skill** that maps each skill to when to reach for it. Keep the router synced whenever a skill is added, renamed, or retired; a router only recommends and cannot fire user-invoked skills on its own.

## Trigger and behavior evals

Before relying on a model-invoked skill, test it across a small set of prompts covering explicit invocation, implicit task descriptions, and at least one **negative trigger** (`should_trigger=false`) where the skill must stay closed. Run each case in an isolated workspace and score observable behavior (commands run, files changed, or skill actions taken) rather than prose quality; if a negative case triggers, narrow the name or description and rerun.
