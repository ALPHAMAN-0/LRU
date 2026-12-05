---
status: accepted
date: 2026-09-23
decision-makers: project maintainers
---

# Use only the standard library, targeting Python 3.9 and later

## Context and Problem Statement

The README says the project needs "nothing to install". The test file runs with `python3 -m unittest`. Pillow is used only to make the screenshots. The code must also run on every Python 3.9 and later interpreter that `make test-all` finds. Which libraries and which language version should the project use?

## Decision Drivers

* Clone and run with no install step
* Code runs on Python 3.9 and later
* Screenshot tooling does not spread into the library

## Considered Options

* Standard library only for the library, the demo and the tests, targeting Python 3.9
* pytest for the test suite
* Newer Python syntax (PEP 604 unions, PEP 695 generics)
* A third-party rendering library for the screenshots everywhere

## Decision Outcome

Chosen option: "Standard library only, targeting Python 3.9", because it is the only option that keeps the install step at zero and still runs on 3.9. Pillow is confined to `scripts/capture_screenshots.py`, which needs it.

The library (`lru_cache.py`), the demo (`demo.py`) and the tests (`test_lru_cache.py`) import only the standard library. The code uses `typing` names such as `Optional` and `Dict`, which work on Python 3.9.

### Consequences

* Good, because the repo is cloned and run with no install step (`README.md`, "Quick start").
* Good, because the same code runs on every interpreter that `make test-all` finds.
* Bad, because type annotations use the older `typing` forms.
* Bad, because the screenshot script still needs Pillow and macOS.

### Confirmation

Rule 3 in `CLAUDE.md` and the imports of `lru_cache.py`, `demo.py` and `test_lru_cache.py` show it. `make test-all` (in the `Makefile`) runs the suite on each Python 3.9+ interpreter found. Static reading alone cannot confirm the 3.9 claim, so that check is run by hand.

## Pros and Cons of the Options

### pytest for the test suite

* Good, because the test syntax is shorter and the runner is richer.
* Bad, because anyone who runs the tests needs an extra install.

### Newer Python syntax (PEP 604 unions, PEP 695 generics)

* Good, because annotations are shorter.
* Bad, because it fails on Python 3.9, and `CLAUDE.md` requires 3.9 compatibility.

### A third-party rendering library for the screenshots everywhere

* Good, because there is one rendering path.
* Bad, because it adds an install step to the whole repo. Pillow is kept to the one script that needs it (`scripts/capture_screenshots.py`).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `lru_cache.py`, `demo.py`, `test_lru_cache.py` (file header), `scripts/capture_screenshots.py` (Pillow import), `CLAUDE.md`, `README.md`, `Makefile` (`test-all`). The earliest git evidence is commit `f40fee6` (2026-09-23), which adds these files. The original reasoning was not recorded; points marked (inferred) are reconstructed.
