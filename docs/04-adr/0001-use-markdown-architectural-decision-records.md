---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the current design are hard to recover. The repo explains its design in `README.md`, `ARCHITECTURE.md`, `CLAUDE.md` and `TASK3.md`, but nothing records the decisions as a list, and the rules for changing the code are spread across those files. How should decisions be recorded so they stay next to the code and are easy to review?

## Decision Drivers

* Decisions stay in the repository, next to the code they describe
* Each decision can be found, reviewed and superseded one at a time
* The records are plain Markdown that renders on GitHub

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code, and has a well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change to the architecture comes with a new ADR in the same commit (or pull request) as the code change, and the [ADR index](README.md) lists every record.

## More Information

Replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `TASK3.md`. The earliest git evidence is commit `3839e85` (2026-12-05), which adds this folder. The original reasoning was not recorded; points marked (inferred) are reconstructed. Decisions made before this ADR were backfilled from the code. See the [ADR index](README.md). MADR: https://adr.github.io/madr/
