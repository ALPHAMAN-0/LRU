# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| Python 3.9 or later. No PEP 695 generics, and no PEP 604 union syntax at runtime. | `CLAUDE.md`, `README.md` |
| Standard library only for the library, the demo and the tests. | `README.md`, `CLAUDE.md` |
| Pillow is allowed only in `scripts/capture_screenshots.py`. | `README.md`, `scripts/capture_screenshots.py` |
| The cache is in memory only. There is no persistence. | `README.md` ("No persistence") |
| `get` returns `-1` on a miss, as the assignment specifies. A `default` argument can change this. | `lru_cache.py` (`MISS`), `README.md` |
| The clock must be monotonic. The default is `time.monotonic`. | `README.md`, `lru_cache.py` |
| Only `_unlink` and `_push_front` may write the pointers of a real node. `_reset_chain` relinks the sentinels. | `CLAUDE.md`, `ARCHITECTURE.md` |
| The screenshot capture needs macOS. It uses `screencapture`, `osascript` and Headless Google Chrome at a fixed path. | `scripts/capture_screenshots.py` |

## Organisational and convention constraints

| Constraint | Source |
|------------|--------|
| `demo.py` output must be byte-identical across runs and at most 80 columns wide. It must not print wall-clock values, addresses or random values. | `CLAUDE.md`, `demo.py` |
| The text logs in photo/ are verbatim program output and are never edited by hand. Regenerate them with `make shots`. | `CLAUDE.md` |
| Any change to pointer code must keep `TestDifferentialAgainstReferenceModel` green. | `CLAUDE.md` |
| `photo/` is a deliverable and is not in `.gitignore`. | `.gitignore` comment, `README.md` |
| The README says the repo was left un-initialised, and no git operations were run for it. | `README.md` ("Publishing to GitHub"), `CLAUDE.md` |

## Conventions

- Public names follow the assignment text, so `Cache` is an alias of `LRUCache`.
- Wrong types raise `TypeError`, and wrong values raise `ValueError` (`README.md`, "Design decisions").
- Internal invariants are checked in the tests, not at run time (`ARCHITECTURE.md`).
