# 3. Context and scope

## Business context

The cache is a library component. Python code creates a cache in its own process and calls it directly. The repo also contains evidence for the design: a demo, a test suite, and screenshots that show real output. No users, accounts, services or data sources are part of the system.

| Partner | Input to the system | Output from the system |
|---------|---------------------|------------------------|
| Calling Python code | Keys and values, TTL values, an optional clock | Stored values, `-1` (or the given default) on a miss, counters |
| A reviewer running the repo | Commands from the README or the Makefile | Printed demo output, test results, screenshot files |
| macOS tools used by the screenshot script | Rendering requests | PNG images |

## Technical context

```mermaid
flowchart LR
    Caller["Python caller code"] -->|"put get peek"| Cache["LRUCache in lru_cache.py"]
    Cache -->|"reads clock"| Clock["time.monotonic or time_fn"]
    Demo["demo.py"] -->|"calls"| Cache
    Tests["test_lru_cache.py"] -->|"calls"| Cache
    Makefile["Makefile"] -->|"runs"| Demo
    Makefile -->|"runs"| Tests
    Shots["scripts/capture_screenshots.py"] -->|"runs as subprocess"| Demo
    Shots -->|"writes"| Photo["photo files"]
    Verify["scripts/verify_photos.py"] -->|"re-runs and hashes"| Demo
    Verify -->|"checks"| Photo
    Shots -->|"renders with"| Tools["Terminal, Headless Chrome or Pillow"]
```

The library has no network, file, database or environment-variable input. The only external I/O is in the screenshot scripts: subprocess calls, `osascript`, `screencapture` and Chrome. Those are not used at run time by the cache.

## Scope

In scope: the cache, its TTL behaviour, the demo, the tests, and the screenshot pipeline.

Out of scope: thread safety, persistence, size-aware eviction, and any network service. `README.md` lists the first three as limitations and does not describe plans to add them.
