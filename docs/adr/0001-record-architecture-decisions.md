# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the day this record was written.

## Context
The app has several decisions that shape it: static export, browser-only processing, the PDF library and the state approach. Most of them are visible only in code and in short notes. A future change could break one of them without anyone noticing. The repository has a root-level architecture note, but it does not record the reasons for each choice.

## Decision
We record architecture decisions as numbered Markdown files in `docs/adr/`, using the format in [template.md](template.md). The index is in [README.md](README.md).

## Alternatives Considered
### Alternative 1: Keep decisions only in the README and architecture notes
- **Pros**: One place for all project information. No extra files.
- **Cons**: The notes describe the system but not the reasons for each choice. Changes to one decision are hard to trace.
- **Why not**: The notes do not hold the reasons or the alternatives. (inferred)

### Alternative 2: Record decisions in pull request descriptions only
- **Pros**: Each decision is tied to the change that made it.
- **Cons**: Pull request text is hard to find later and is not versioned with the code.
- **Why not**: (inferred) The team wants decisions next to the code, in Markdown.

## Consequences
### Positive
- New readers can see why the app is built the way it is.
- A change to a decision needs a new record, which makes the change visible.

### Negative
- Each significant change needs an extra file.

### Risks
- Records may be skipped for small changes that later turn out to matter. The rule in [docs/README.md](../README.md) asks for a record for any new architectural decision.
