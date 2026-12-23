# Taruvi design context

Each document is read in a different situation; none duplicates another.
If you find the same value in two files, that is a bug — delete one.

## What to read when

| You are… | Read |
| --- | --- |
| Building UI inside a Taruvi app: provider wiring, hooks, list/filter/sort/pagination | `taruvi-refine-providers` skill (in `Taruvi-ai/taruvi-skills`) |
| Building UI inside a Taruvi app: which component, which prop | the app's existing components and its UI library's own docs |
| Deciding what to build, or how it should behave | `UX.md` |
| Building Taruvi-looking UI with no component library | `DESIGN.md` |
| Orienting in a specific app repo | that repo's own `AGENTS.md` |

## The files

### `DESIGN.md` — tokens and visual rationale

Follows the open DESIGN.md format: machine-readable tokens in YAML front matter,
rationale in prose. Lint with `npx @google/design.md lint DESIGN.md`; export to
Tailwind or DTCG with `npx @google/design.md export`.

**Scope matters.** This file describes how to build Taruvi-looking UI from
scratch. That is correct for external design tools, prototyping, and client
demos. Inside a Taruvi app it is the wrong file — using it there produces
duplicate components that drift from the real ones.

Its Token Contract section lists which token *names* every valid Taruvi
`DESIGN.md` must define, including a client's reskinned copy — the names are
the shared contract, not the values behind them.

### `UX.md` — what to build and why

User model, world model, research synthesis, glossary, interaction standards,
page patterns. Rules here are behavioral, not visual.

Three sections are deliberately unfilled — Research Synthesis, and parts of the
user and world models. They are the highest-leverage content in the whole set,
and inventing them would have been worse than leaving them empty. A finding
belongs here only if it changes what gets generated.

### `AGENTS.md` — per-app orientation

Template. Copy into each app repo and fill in the paths. Deliberately separate
from the shared docs because paths differ per app and go stale fastest.

A client's own `DESIGN.md` (a rebrand/reskin) also lives per-app, next to that
app's `themeOptions.ts` — never in this shared repo. See `DESIGN.md`'s Do's and
Don'ts for what must carry over from Taruvi's default and what must be
re-verified.

## Maintaining this

The set is never finished. It changes when the product changes, when research
lands, and when you catch an agent getting something wrong — that last one is an
input, not a failure. Log the correction rather than re-prompting around it.

Two hazards worth naming, both found while building this:

**Named exception lists certify everything absent from them.** A rule that said
two specific chips needed a measured label left two other failing chips
shipping unnoticed for as long as the rule existed. Prefer a rule that applies
to a whole family with no exceptions, and enforce it in lint.

**Rules without reasons don't generalize.** A prohibition tells an agent what
not to do on a screen you anticipated. The user model tells it what to do on one
you didn't.

## UTM Tracking

https://taruvibase.com/?utm_source=github&utm_medium=readme&utm_campaign=ui-guidelines
