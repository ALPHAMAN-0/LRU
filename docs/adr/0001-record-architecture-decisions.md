# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the date this record was written. The repo has no dated decision log.

## Context

The repo explains its design in several places: `README.md` (data structures and trade-offs), `ARCHITECTURE.md` (pointer surgery and invariants), `CLAUDE.md` (rules for changes) and `TASK3.md` (short answers on design choices). Nothing says where decisions are recorded as a list, and the rules for changing the code are spread across these files. Future changes need one place to see why things are the way they are.

## Decision

We record architecture decisions as numbered Markdown files in `docs/adr/`, in the Nygard format. Each file is short and covers one decision. An accepted ADR is never rewritten. A later decision supersedes it with a new ADR.

## Alternatives Considered

### Alternative 1: Keep the rationale only in README.md and ARCHITECTURE.md
- **Pros**: No new files. The rationale already exists in those two files.
- **Cons**: Decisions are mixed with usage notes and cannot be found or superseded one at a time.
- **Why not**: The rationale is spread across several files and has no status or history (inferred).

### Alternative 2: Use a wiki or an issue tracker
- **Pros**: Easy to edit.
- **Cons**: Lives outside the repo, so it drifts from the code and is not reviewed with code changes.
- **Why not**: Not used in this repo (inferred).

## Consequences

### Positive
- Each design choice has one file with its context, alternatives and trade-offs.
- Superseded decisions stay visible.

### Negative
- Authors must write an ADR when they make a structural change.

### Risks
- ADRs can become stale if they are not updated when the code changes. The index and the docs README say that new decisions go in the same pull request as the code.
