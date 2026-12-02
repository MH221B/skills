# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

## Context when exploring

Inspect the relevant code and observable behavior, `AGENTS.md`, and `README.md` first. Code and observable behavior establish what exists; instructions and docs may describe intended behavior. Flag discrepancies and clarify intent before changing behavior when needed.

The following are optional, if present:

- **`CONTEXT.md` or `GLOSSARY.md`** at the repo root, or
- **`CONTEXT-MAP.md`** at the repo root if it exists: it points at one `CONTEXT.md` per context. Read each one relevant to the topic.
- **`docs/adr/`**: read ADRs that touch the area you're about to work in. In multi-context repos, also check `src/<context>/docs/adr/` for context-scoped decisions.

If these files don't exist, proceed without them. Don't create or suggest domain docs merely to use an engineering skill.

## File structure

Single-context repo (most repos):

```
/
├── CONTEXT.md
├── docs/adr/
│   ├── 0001-event-sourced-orders.md
│   └── 0002-postgres-for-write-model.md
└── src/
```

Multi-context repo (presence of `CONTEXT-MAP.md` at the root):

```
/
├── CONTEXT-MAP.md
├── docs/adr/                          ← system-wide decisions
└── src/
    ├── ordering/
    │   ├── CONTEXT.md
    │   └── docs/adr/                  ← context-specific decisions
    └── billing/
        ├── CONTEXT.md
        └── docs/adr/
```

## Use the glossary's vocabulary

When your output names a domain concept, use the terminology established in the code. An existing glossary can help; flag terminology that conflicts with the code.

If a concept is not in a glossary, do not create or update one unless that is within the user's request.

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0007 (event-sourced orders): but worth reopening because…_
