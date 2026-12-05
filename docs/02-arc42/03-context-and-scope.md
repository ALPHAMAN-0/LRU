# 3. Context and scope

This section says what the system talks to, from the business and the technical side, and where its boundary lies.

## Business context

The cache is a library component. Python code creates a cache in its own process and calls it directly. The repo also contains evidence for the design: a demo, a test suite, and screenshots that show real output. No users, accounts, services or data sources are part of the system.

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Calling Python code | Keys and values, TTL values, an optional clock | Stored values, `-1` (or the given default) on a miss, counters |
| A reviewer running the repo | Commands from the README or the Makefile | Printed demo output, test results, screenshot files |
| macOS tools used by the screenshot script | Rendering requests | PNG images |

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Public API of `LRUCache` | Python method calls (`put`, `get`, `peek`, `keys`, `items`, `purge_expired`, `clear`) | In process, Python import |
| Clock | `time_fn`, default `time.monotonic` | In process |
| Demo, tests and photo check | Commands: `python3 demo.py`, `python3 -m unittest`, `scripts/verify_photos.py` | Shell, `make` |
| Screenshot renderers | Subprocess calls to `osascript`, `screencapture` and Chrome, or Pillow drawing | Local processes |

The diagram is in [C4 Level 1: System Context](../03-c4-model/01-system-context.md). The library has no network, file, database or environment-variable input. The only external I/O is in the screenshot scripts, which call subprocesses and write files under `photo/`.

## Scope

In scope: the cache, its TTL behaviour, the demo, the tests, and the screenshot pipeline.

Out of scope: thread safety (see [ADR-0006](../04-adr/0006-no-lock-callers-own-mutual-exclusion.md)), persistence, size-aware eviction, and any network service. `README.md` lists the first three as limitations and does not describe plans to add them.

**Evidence:** `README.md` ("Known limitations"), `lru_cache.py`, `demo.py`, `scripts/capture_screenshots.py`, `scripts/verify_photos.py`
