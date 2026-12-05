# C4 Level 2: Container, LRU Cache

This diagram zooms into the LRU Cache system. It shows the seven parts that run or store data separately: the library, the program that uses it, the tests, the screenshot tools, and the evidence files. It is for technical people.

```mermaid
flowchart TB
    dev(["<b>Calling developer</b><br/>[Person]"])
    rev(["<b>Reviewer</b><br/>[Person]"])
    subgraph boundary ["LRU Cache [Software System]"]
        lib["<b>Cache Library</b><br/>[Container: Python module]<br/>LRU cache with TTL, in lru_cache.py"]
        demo["<b>Demo Program</b><br/>[Container: Python script]<br/>Runs the spec example, eviction and TTL, from real cache calls"]
        tests["<b>Unit Test Suite</b><br/>[Container: unittest]<br/>92 tests, including differential tests"]
        shots["<b>Screenshot Pipeline</b><br/>[Container: Python script]<br/>Runs the demo and writes PNG and text evidence"]
        verify["<b>Photo Verifier</b><br/>[Container: Python script]<br/>Re-runs each shot and checks hashes"]
        make["<b>Make Targets</b><br/>[Container: GNU Make]<br/>Wraps demo, test, test-all, shots and verify"]
        photo[("<b>Evidence Store</b><br/>[Container: text, PNG and JSON files]<br/>Verbatim logs, screenshots and MANIFEST.json")]
    end
    py["<b>Calling Python program</b><br/>[External System]"]
    clk["<b>Operating system clock</b><br/>[External System]"]
    chrome["<b>Google Chrome</b><br/>[External System]"]
    mac["<b>macOS tools</b><br/>[External System]"]
    pil["<b>Pillow</b><br/>[External System]<br/>Image library, used as the last-resort renderer"]

    dev -->|"Imports and calls<br/>[Python]"| lib
    py -->|"Imports and calls<br/>[Python]"| lib
    rev -->|"Runs<br/>[make]"| make
    make -->|"Runs<br/>[python3]"| demo
    make -->|"Runs<br/>[python3 -m unittest]"| tests
    make -->|"Runs<br/>[python3]"| shots
    make -->|"Runs<br/>[python3]"| verify
    demo -->|"Calls put, get, peek<br/>[in process]"| lib
    tests -->|"Calls and compares with<br/>[in process]"| lib
    tests -->|"Runs the demo in a subprocess<br/>[python3]"| demo
    shots -->|"Runs the demo once per shot<br/>[subprocess]"| demo
    shots -->|"Writes PNG and text<br/>[file write]"| photo
    verify -->|"Re-runs the demo<br/>[subprocess]"| demo
    verify -->|"Compares logs and hashes with<br/>[file read]"| photo
    lib -->|"Reads time for TTL<br/>[time.monotonic]"| clk
    shots -->|"Renders with<br/>[headless]"| chrome
    shots -->|"Captures Terminal with<br/>[osascript, screencapture]"| mac
    shots -->|"Renders with fallback<br/>[Python import]"| pil

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class dev,rev c4person
    class lib,demo,tests,shots,verify,make c4container
    class photo c4container
    class py,clk,chrome,mac,pil c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Cache Library | Container | Python 3.9+, `lru_cache.py` | The cache: `put`, `get`, `peek`, TTL and counters |
| Demo Program | Container | Python, `demo.py` | Prints the spec example, the eviction walkthrough and the TTL demo from real cache state |
| Unit Test Suite | Container | `unittest`, `test_lru_cache.py` | Checks the library, the demo contract and the invariants |
| Screenshot Pipeline | Container | Python, `scripts/capture_screenshots.py` | Runs the demo once per shot, renders it, and writes the evidence files |
| Photo Verifier | Container | Python, `scripts/verify_photos.py` | Re-runs each shot and checks logs and hashes |
| Make Targets | Container | GNU Make, `Makefile` | Wrappers for the commands |
| Evidence Store | Container | Files, `photo/` | Verbatim `.txt` logs, `.png` images and `MANIFEST.json` |
| Calling Python program | External system | Python | Uses the library in its own process |
| Operating system clock | External system | `time.monotonic` | Source of time for TTL |
| Google Chrome | External system | Headless Chrome | Screenshot path B |
| macOS tools | External system | `osascript`, `screencapture` | Screenshot path A (needs permission) |
| Pillow | External system | Python package | Screenshot path C, last resort |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Calling developer | Cache Library | Imports and calls the cache | Python |
| Calling Python program | Cache Library | Imports and calls the cache | Python |
| Reviewer | Make Targets | Runs the wrapped commands | make |
| Make Targets | Demo Program, Unit Test Suite, Screenshot Pipeline, Photo Verifier | Runs each one | python3 |
| Demo Program | Cache Library | Calls `put`, `get`, `peek` and reads `stats` | in process |
| Unit Test Suite | Cache Library | Calls the cache and compares it with a reference model | in process |
| Unit Test Suite | Demo Program | Checks the demo output contract | subprocess |
| Screenshot Pipeline | Demo Program | Runs each shot once | subprocess |
| Screenshot Pipeline | Evidence Store | Writes PNG, then the text log, then the manifest | file write |
| Photo Verifier | Demo Program | Re-runs each command | subprocess |
| Photo Verifier | Evidence Store | Compares logs and hashes | file read |
| Cache Library | Operating system clock | Reads time for TTL | `time.monotonic` (inferred from the default `time_fn`) |
| Screenshot Pipeline | Google Chrome, macOS tools, Pillow | Renders the output, by the first path that works | headless, osascript, screencapture, Python import |

**Evidence:** `Makefile`, `demo.py`, `test_lru_cache.py` (`TestDemoContract` runs the demo in a subprocess), `scripts/capture_screenshots.py`, `scripts/verify_photos.py`, `photo/MANIFEST.json`, `lru_cache.py`
