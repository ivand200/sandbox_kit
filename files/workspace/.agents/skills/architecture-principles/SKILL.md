---
name: architecture-principles
description: Apply module/interface architecture principles during design, implementation, and review. Use for deep modules, seams, adapters, interface-first proof, coupling, cohesion, and abstraction tradeoffs.
---

# Architecture Principles

Architecture starts with modules and interfaces.

Use `LANGUAGE.md` vocabulary exactly: `Module`, `Interface`, `Implementation`, `Depth`, `Seam`, `Adapter`, `Leverage`, and `Locality`. Do not drift into "component," "service," "API," or "boundary." Full definitions live in `skills/glossary/LANGUAGE.md` and `$CODEX_HOME/skills/glossary/LANGUAGE.md`.

Prefer deep modules: small, stable interfaces that hide meaningful implementation complexity and give callers leverage while preserving locality for maintainers.

Decision priority: correctness, clarity, simplicity, maintainability, then deduplication.

## Rules

- Start from the module and its interface: what callers must know, and what implementation details stay hidden.
- Keep related behavior together; split modules around ownership of design decisions, not processing steps alone.
- The interface is the test surface. Callers and tests should cross the same seam.
- Use the deletion test: if deleting a module removes complexity, it was a pass-through; if complexity reappears across callers, the module was earning its keep.
- Add abstraction only when it hides real complexity, creates locality, supports real variation, enables useful adapters, or stabilizes an important interface.
- Avoid shallow modules: speculative hooks, pass-through wrappers, catch-all modules, and interfaces that expose implementation details.
- One adapter means a hypothetical seam. Two adapters mean a real seam.

## Friction Signals

Recommend architecture changes only when there is real friction: concepts scattered across many modules, interfaces nearly as complex as implementations, repeated caller rules, tests reaching past interfaces, or small changes requiring many caller edits.

## Output Lens

When useful, explain: `Module`, `Seam`, `Interface`, hidden `Implementation`, depth/leverage/locality, adapters, tests/proof, and complexity avoided.
