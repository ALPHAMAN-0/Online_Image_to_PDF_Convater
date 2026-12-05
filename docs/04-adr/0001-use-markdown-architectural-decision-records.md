---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

The decisions that shape this app (static export, browser-only processing, the PDF library, the state approach, the UI stack and the hosting target) were visible only in code and in short notes at the repository root. The notes describe the system but not the reasons for each choice. A future change could break one of these decisions without anyone noticing. How should decisions be recorded so they stay next to the code and are easy to review?

## Decision Drivers

* Reasons and alternatives must be recoverable later, not only the outcome
* Records must live in the repository and change with the code
* The format should be a well-known standard that needs no tooling

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, changes in the same commit (or pull request) as the code change, and has a well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the app is built the way it is.
* Good, because a change to a decision needs a new record, which makes the change visible.
* Bad, because each significant change needs a short extra document.

### Confirmation

Changes to the architecture come with a new ADR in the same commit (or pull request) as the code change. The [ADR index](README.md) lists every record.

## More Information

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. The content above is the same decision, in MADR format.

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: commit `84fa374` (2026-12-05), which added the first records under `docs/`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Decisions made before this record were backfilled into the [ADR index](README.md). MADR: https://adr.github.io/madr/
