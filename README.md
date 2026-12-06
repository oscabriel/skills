# Agent Skills

A small collection of agent skills I use locally. Each skill lives in a top-level directory with its own `SKILL.md` and any supporting reference files beside it.

## Install

Install with [skills.sh](https://skills.sh):

```bash
npx skills@latest add oscabriel/skills
```

## Skills

### Handoff and Pickup

[`handoff`](./handoff/SKILL.md) writes a handoff doc to `~/.agents/handoffs/<project>/` at the end of a session. [`pickup`](./pickup/SKILL.md) reads the newest one at the start of the next, checks it against git, and briefs you in a few lines. `/handoff relay` also relaunches the same agent in a new herdr pane that picks the doc up. [`pickup/README.md`](./pickup/README.md) covers how the two fit and how to invoke them in each harness. `handoff` began as [mattpocock's `handoff` skill](https://github.com/mattpocock/skills).

### Replicant

[`replicant`](./replicant/SKILL.md) is a source-first research skill for external repositories and libraries. It directs agents to use a durable local clone shelf (`<clone_root>/<host>/<owner>/<repo>`, lowercased) instead of stale docs, web snippets, or generated summaries, while keeping drive-by lookups out of the shelf.

#### Config

Optional local config lives in `~/.config/replicant.toml` (never inside `SKILL.md`):

```toml
clone_root = "~/Developer/clones"
transport = "ssh" # or "https"
```

Without a config file, Replicant uses `~/Developer/clones` if present, otherwise `~/clones`, and defaults to `https`. New shelf clones default to `--filter=blob:none --depth=1` and unshallow on demand when git archaeology is needed.

#### Usage

Ask the agent about an external repo, library, or source-backed behavior, for example:

```text
Use replicant to look up facebook/react. How does Suspense handle thrown promises?
```

### Docs to Types

[`docs-to-types`](./docs-to-types/SKILL.md) converts clarified domain context into compile-visible architecture before business behavior is implemented. It is meant for the moment after a plan, grill session, ADR, or domain discussion has produced durable decisions, but before the agent starts coding product workflows.

The skill helps turn approved context into:

- domain types, schemas, brands, and invariants;
- discriminated unions and state models;
- smart constructors and parsers at system edges;
- service and adapter seams;
- typed result and error families;
- composition, layer, and module topology;
- production and test call stacks;
- dependency-direction checks where practical.

#### Setup

The setup for this skill is a thorough `grill-with-docs` session first. Use grilling to produce or update the context docs this skill will turn into types:

- canonical domain terms in `CONTEXT.md`;
- ADRs for durable architectural decisions;
- approved notes/specs from the grill session.

If that context does not exist yet, run `grill-with-docs` before `docs-to-types`.

#### Usage

Use it when the project already has enough agreed context to encode structure safely, for example:

```text
Use docs-to-types to turn these grill-with-docs decisions into domain types, service seams, typed errors, and dependency boundaries. Do not implement business behavior yet.
```

Docs to Types should not create product workflows, fake persistence, fake network behavior, or speculative implementation logic. Its job is to make the intended architecture hard to accidentally violate before feature work begins.
