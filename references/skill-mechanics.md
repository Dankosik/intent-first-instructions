# Skill mechanics

Skill-specific packaging rules extending [`SKILL.md`](../SKILL.md): invocation mode, frontmatter discovery, inter-skill dependencies, splitting by invocation, router skills, and trigger evals.

## Invocation mode

Split skills cleanly by role along the two loads in [`SKILL.md`](../SKILL.md#the-two-loads):

- **Model-invoked** (default — **reusable disciplines and shared references**): omits `disable-model-invocation` (and the Codex `policy` block). Its `description` acts as a top-level **context pointer** so the agent can fire it autonomously and other skills can call it (humans can still invoke it by name). Use only when autonomous discovery or skill-to-skill reach earns permanent `context load`.
- **User-invoked** (**workflow orchestrators**): sets `disable-model-invocation: true` (and `policy.allow_implicit_invocation: false` when shipping `agents/openai.yaml`). Zero `context load`, paid in human `cognitive load`. Make `description` a one-line human summary without trigger lists, and optionally add `argument-hint`.

Shared reference follows the same rule:

- When several skills (or the agent autonomously) need shared reference, a **model-invoked all-reference skill** is a clean single home reached via the skill tool.
- When two **user-invoked** skills share reference, neither can invoke the other: move the shared reference to a plain file outside the skill system and link it from both.

## Frontmatter, layout, and human docs

- `name`: lowercase kebab-case matching the folder name (`^[a-z0-9]+(?:-[a-z0-9]+)*$`). Make the name self-descriptive: some harnesses omit descriptions from the default skill list and show only names and paths, so the name itself carries the leading concept (and root repository instructions may need a short routing table for autonomous discovery).
- `description` (model-invoked): apply the **context pointer** rules in [`SKILL.md`](../SKILL.md#information-hierarchy-and-context-pointers) and keep it under ~300 characters so harnesses that truncate long skill lists preserve the triggers.
- **Strict YAML validity:** validate every `SKILL.md` frontmatter with a strict YAML parser (`uniqueKeys: true`), quoting values that contain `: ` or start with YAML indicator characters so installers never silently skip the skill.
- Store disclosed branch reference in sibling `references/*.md` files behind sharp context pointers at the top of `SKILL.md`.
- Keep `SKILL.md` strictly agent-facing; put human onboarding, rationale, common questions, and external `"it's working if"` tells in `README.md` or a separate docs page without copying `SKILL.md`'s steps.

## Inter-skill dependencies and portability

- **Operative vs router prose:** in an operative step that requires another model-invoked skill, explicitly instruct the agent to invoke the skill tool with that skill's bare name (leaving out harness-specific `/` trigger syntax), and state two separate calls when a step needs two skills. In human-facing routers or docs that only recommend skills without invoking them, plain `/skill` labels are fine.
- **User-invoked preconditions:** no skill can fire a user-invoked skill. When a user-invoked skill is a precondition, instruct the agent to tell the user to run it.
- **Hard vs soft dependencies:** include an explicit setup or precondition pointer only for **hard dependencies** where missing config makes output wrong. Use a light passive reference for **soft dependencies** that degrade gracefully.
- **Harness neutrality and team policy:** keep shared skills free of harness-specific UI tools (for example, a host's question picker) and team-specific workflow policies (such as when docs commit relative to code); those belong in each user's or repo's `AGENTS.md`/`CLAUDE.md`. Keep canonical skill names stable across harness built-in collisions — resolve clashes through namespaced invocation or harness settings rather than renaming or aliasing.

## Splitting by invocation and router skills

- **Splitting by invocation:** extract a separate model-invoked skill only when a distinct **leading word** should trigger it independently, or when multiple skills need to reach it. (For splitting multi-stage workflows against premature completion, see [`SKILL.md`](../SKILL.md#completion-criteria-and-sequence-boundaries).)
- **Router skills:** when user-invoked skills grow beyond what a human comfortably remembers, add one user-invoked **router skill** that maps each skill to when to reach for it. Keep the router synced whenever a skill is added, renamed, or retired; a router recommends and cannot fire user-invoked skills on its own.

## Trigger and behavior evals

Before relying on a model-invoked skill, test it across a small set of prompts covering explicit invocation, implicit task descriptions, and at least one **negative trigger** (`should_trigger=false`) where the skill must stay closed. Run each case in an isolated workspace and score observable behavior (commands run, files changed, or skill actions taken) rather than prose quality; if a negative case triggers, narrow the name or description and rerun.
