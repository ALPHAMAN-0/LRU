# 2. Architecture constraints

This section lists the limits the design must respect: technical, organisational and conventions.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Python 3.9 or later. No PEP 695 generics, and no PEP 604 union syntax at runtime. | `CLAUDE.md`, `README.md`, [ADR-0003](../04-adr/0003-standard-library-only-python-3-9-plus.md) |
| Standard library only for the library, the demo and the tests. | `README.md`, `CLAUDE.md`, [ADR-0003](../04-adr/0003-standard-library-only-python-3-9-plus.md) |
| Pillow is allowed only in `scripts/capture_screenshots.py`. | `README.md`, `scripts/capture_screenshots.py` |
| The cache is in memory only. There is no persistence. | `README.md` ("No persistence") |
| `get` returns `-1` on a miss, as the assignment specifies. A `default` argument can change this. | `lru_cache.py` (`MISS`), `README.md` |
| The clock must be monotonic. The default is `time.monotonic`. | `README.md`, `lru_cache.py`, [ADR-0004](../04-adr/0004-lazy-expiry-with-monotonic-injectable-clock.md) |
| Only `_unlink` and `_push_front` may write the pointers of a real node. `_reset_chain` relinks the sentinels. | `CLAUDE.md`, `ARCHITECTURE.md` |
| The screenshot capture needs macOS. It uses `screencapture`, `osascript` and headless Google Chrome at a fixed path. | `scripts/capture_screenshots.py` (`CHROME`) |

## Organisational and convention constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| `demo.py` output must be byte-identical across runs and at most 80 columns wide. It must not print wall-clock values, addresses or random values. | `CLAUDE.md`, `demo.py`, `TestDemoContract` |
| The text logs in `photo/` are verbatim program output and are never edited by hand. Regenerate them with `make shots`. | `CLAUDE.md`, `scripts/capture_screenshots.py` |
| Any change to pointer code must keep `TestDifferentialAgainstReferenceModel` green. | `CLAUDE.md`, [ADR-0005](../04-adr/0005-differential-testing-against-ordereddict-oracle.md) |
| `photo/` is a deliverable and is not in `.gitignore`. | `.gitignore` comment, `README.md` ("Publishing to GitHub") |
| The `README.md` "Publishing to GitHub" section says the repo was left un-initialised. The repo now has git history (first commit 2026-09-23), so that section describes an earlier state (inferred). | `README.md`, `git log` |

## Conventions

- Public names follow the assignment text, so `Cache` is an alias of `LRUCache`.
- Wrong types raise `TypeError`, and wrong values raise `ValueError` (`README.md`, "Design decisions and trade-offs").
- Internal invariants are checked in the tests, not at run time (`ARCHITECTURE.md`).
- The code is not thread-safe by design; see [ADR-0006](../04-adr/0006-no-lock-callers-own-mutual-exclusion.md).

**Evidence:** `CLAUDE.md`, `README.md`, `ARCHITECTURE.md`, `lru_cache.py`, `demo.py`, `.gitignore`, `scripts/capture_screenshots.py`
