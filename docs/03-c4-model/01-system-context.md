# C4 Level 1: System context, LRU Cache

This diagram shows the LRU cache as one box, the people who use it, and the external systems it touches. It is for everyone.

```mermaid
flowchart TB
    dev(["<b>Calling developer</b><br/>[Person]<br/>Imports the cache into Python code"])
    rev(["<b>Reviewer</b><br/>[Person]<br/>Runs the demo, the tests and the photo check"])
    lru["<b>LRU Cache</b><br/>[Software System]<br/>Fixed-size least-recently-used cache with optional TTL"]
    py["<b>Calling Python program</b><br/>[External System]<br/>Holds the cache in its own process"]
    clk["<b>Operating system clock</b><br/>[External System]<br/>Supplies monotonic time for TTL"]
    chrome["<b>Google Chrome</b><br/>[External System]<br/>Renders the captured output to PNG"]
    mac["<b>macOS tools</b><br/>[External System]<br/>Terminal capture and screencapture"]

    dev -->|"Calls put, get and peek in process<br/>[Python import]"| lru
    rev -->|"Runs the demo, tests and photo check<br/>[shell and make]"| lru
    py -->|"Holds and calls the cache<br/>[Python import]"| lru
    lru -->|"Reads monotonic time using<br/>[time.monotonic]"| clk
    lru -->|"Renders screenshots using<br/>[subprocess, headless]"| chrome
    lru -->|"Captures Terminal output using<br/>[osascript and screencapture]"| mac

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class dev,rev c4person
    class lru c4system
    class py,clk,chrome,mac c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Calling developer | Person | Python | Writes code that imports `Cache` |
| Reviewer | Person | Make, Python | Checks the demo output, the tests and the screenshots |
| LRU Cache | Software system | Python 3.9+, standard library | Stores up to `capacity` entries and evicts the least recently used one |
| Calling Python program | External system | Python | Any program that imports the cache (not part of this repo) |
| Operating system clock | External system | `time.monotonic` | Gives the time used for TTL deadlines (the default clock) |
| Google Chrome | External system | Headless Chrome, at a fixed macOS path | Draws the captured text as a PNG (screenshot path B) |
| macOS tools | External system | `osascript`, `screencapture` | Captures a Terminal window (screenshot path A, when permitted) |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Calling developer | LRU Cache | Calls `put`, `get` and `peek` | Python import |
| Reviewer | LRU Cache | Runs the demo, the tests and the photo check | Shell and `make` |
| Calling Python program | LRU Cache | Holds the cache in its own process | Python import |
| LRU Cache | Operating system clock | Reads the time for TTL | `time.monotonic` (inferred from `time_fn` default) |
| LRU Cache | Google Chrome | Renders the captured output | subprocess (headless) |
| LRU Cache | macOS tools | Captures the Terminal output | subprocess (`osascript`, `screencapture`) |

**Evidence:** `lru_cache.py` (`time_fn` default), `scripts/capture_screenshots.py` (`CHROME`, `screencapture`, `osascript`), `README.md` ("Output screenshots"), `demo.py`
