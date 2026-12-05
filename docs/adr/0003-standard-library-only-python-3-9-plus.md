# ADR-0003: Use only the standard library, targeting Python 3.9 and later

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The README says the project needs "nothing to install". The test file header says it runs with `python3 -m unittest` and that pytest is not required. Pillow is used only by `scripts/capture_screenshots.py`, which makes the screenshots. `CLAUDE.md` says the code must stay Python 3.9 compatible, with no PEP 695 generics and no `X | Y` syntax at runtime. `make test-all` runs the suite on each Python 3.9+ found.

## Decision

The library (`lru_cache.py`), the demo (`demo.py`) and the tests (`test_lru_cache.py`) use only the standard library. Pillow is confined to `scripts/capture_screenshots.py`. The code uses `typing` names such as `Optional` and `Dict`, which work on Python 3.9.

## Alternatives Considered

### Alternative 1: pytest for the test suite
- **Pros**: Shorter test syntax and a richer runner.
- **Cons**: An extra install step for anyone who runs the tests.
- **Why not**: The test file states that pytest is not required (inferred from the stated goal of no install step).

### Alternative 2: Newer Python syntax (PEP 604 unions, PEP 695 generics)
- **Pros**: Shorter type annotations.
- **Cons**: Fails on Python 3.9.
- **Why not**: `CLAUDE.md` requires 3.9 compatibility.

### Alternative 3: Third-party libraries for rendering the screenshots everywhere
- **Pros**: One rendering path.
- **Cons**: Adds an install step to the whole repo.
- **Why not**: Pillow is kept to the one script that needs it (`scripts/capture_screenshots.py` docstring).

## Consequences

### Positive
- Clone and run with no install step (`README.md`, Quick start).
- The same code runs on every interpreter that `make test-all` finds.

### Negative
- Type annotations use the older `typing` forms.
- The screenshot script still needs Pillow and macOS.

### Risks
- The Python 3.9 claim depends on `make test-all` being run on 3.9. Static reading alone cannot confirm it.
