---
name: setup-domain-docs
description: Optionally set up a domain-docs convention and consumer rules for a project when the user wants one. Writes an `## Agent skills` block in AGENTS.md/CLAUDE.md and `docs/agents/domain.md` after confirmation.
disable-model-invocation: true
---

# Setup Domain Docs

When requested, scaffold a per-repo domain-docs configuration. Engineering skills do not require this setup or domain docs: code and observable behavior are the source of truth for what exists, while `AGENTS.md`, `README.md`, existing domain docs, and ADRs provide instructions or context.

This is a prompt-driven skill, not a deterministic script. Explore, present what you found, confirm with the user, then write.

## Process

### 1. Explore

Look at the current repo to understand its starting state. Read whatever exists; don't assume:

- `CONTEXT.md`, `GLOSSARY.md`, and their maps at the repo root, if present
- `docs/adr/` and any `src/*/docs/adr/` directories (multi-context repos)
- `AGENTS.md` and `CLAUDE.md` at the repo root: does either exist? Is there already an `## Agent skills` section in either?
- `docs/agents/`: does this skill's prior output already exist?

### 2. Present findings and ask

Summarise what's present and what's missing. Then confirm the domain-docs layout.

> Explainer: Domain docs can record a project's language and decisions, but are optional. Skills should inspect the code and observable behavior, use `AGENTS.md` for instructions and `README.md` for orientation, and flag disagreements between docs and code.

Confirm the layout:

- **Single-context**: one `CONTEXT.md` + `docs/adr/` at the repo root. Most repos are this.
- **Multi-context**: `CONTEXT-MAP.md` at the root pointing to per-context `CONTEXT.md` files (typically a monorepo).

### 3. Confirm and edit

Show the user a draft of:

- The `## Agent skills` block to add to whichever of `CLAUDE.md` / `AGENTS.md` is being edited (see step 4 for selection rules)
- The contents of `docs/agents/domain.md`

Let them edit before writing.

### 4. Write

**Pick the file to edit:**

- If `CLAUDE.md` exists, edit it.
- Else if `AGENTS.md` exists, edit it.
- If neither exists, ask the user which one to create: don't pick for them.

Never create `AGENTS.md` when `CLAUDE.md` already exists (or vice versa): always edit the one that's already there.

If an `## Agent skills` block already exists in the chosen file, update its contents in-place rather than appending a duplicate. Don't overwrite user edits to the surrounding sections.

The block:

```markdown
## Agent skills

### Domain docs

[one-line summary of layout: "single-context" or "multi-context"]. See `docs/agents/domain.md`.
```

Then write `docs/agents/domain.md` using the [domain.md](./domain.md) seed template in this skill folder as a starting point.

### 5. Done

Tell the user the setup is complete and which engineering skills will now read from `docs/agents/domain.md`. Mention they can edit `docs/agents/domain.md` directly later: re-running this skill is only necessary if the repo moves between single- and multi-context layouts.
