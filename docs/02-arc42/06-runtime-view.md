# 6. Runtime view

This section shows three scenarios: two library calls and the screenshot pipeline.

## Scenario 1: `put` on a full cache evicts the LRU entry

The cache has capacity 2. Before the call it holds `A` (most recent) and `B` (least recent), in the order `A, B`. This matches step 4 of the spec example that `demo.py --section basic` prints.

```mermaid
sequenceDiagram
    participant Caller
    participant Cache as LRUCache
    participant Map as _map
    participant List as linked list
    Caller->>Cache: put C 30
    Cache->>Map: look up C
    Map-->>Cache: not present
    Note over Cache: insert path, cache is full
    Cache->>List: victim is tail.prev, B
    Cache->>List: unlink B
    Cache->>Map: delete B
    Cache->>Map: store new node for C
    Cache->>List: push C at the front as MRU
    Cache-->>Caller: returns nothing
```

If the key already exists, the update path runs instead. It moves the node to the front and never evicts. A dead entry at the LRU end is also reclaimed before a live one is evicted (`lru_cache.py`, `put`).

## Scenario 2: `get` on an expired entry

The cache was built with `default_ttl=5.0` and the entry was written at t=0. The call happens at t=5.0 (`demo.py --section ttl`).

```mermaid
sequenceDiagram
    participant Caller
    participant Cache as LRUCache
    participant Map as _map
    participant List as linked list
    Caller->>Cache: get session1
    Cache->>Map: look up session1
    Map-->>Cache: node with expires_at 5.0
    Cache->>Cache: now is 5.0, so now is at or past the deadline
    Cache->>List: unlink the node
    Cache->>Map: delete session1
    Cache->>Cache: expirations plus 1, misses plus 1
    Cache-->>Caller: default -1
```

A live entry takes the hit path instead. It increments `hits`, moves the node to the front, and returns the value.

## Scenario 3: generating the screenshots

`make shots` runs `scripts/capture_screenshots.py`. The script runs each demo command once, validates the rendered image, and then writes the files. `scripts/verify_photos.py` repeats the check later.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Shots as Capture script
    participant Demo as Demo program
    participant Photo as Photo folder
    participant Verify as Verify script
    Dev->>Shots: make shots
    Shots->>Demo: run section with PYTHONHASHSEED 0
    Demo-->>Shots: verbatim stdout
    Shots->>Shots: render with Terminal, then Chrome, then Pillow
    Shots->>Shots: check pixels against sentinel background
    Shots->>Photo: write PNG, then the txt log
    Shots->>Photo: rewrite MANIFEST.json
    Dev->>Verify: make verify
    Verify->>Demo: re-run the same command
    Verify->>Photo: compare log and hashes
```

The renderer tries three paths in order. The Terminal path needs macOS Screen Recording and Automation permissions. The Chrome path needs Google Chrome at the path set in the script. Pillow is the last resort. The manifest in `photo/MANIFEST.json` records which path was used for each image. The recorded captures in `photo/MANIFEST.json` used headless Chrome; the Terminal path was skipped because Screen Recording was not granted.

**Evidence:** `lru_cache.py`, `demo.py`, `scripts/capture_screenshots.py`, `scripts/verify_photos.py`, `photo/MANIFEST.json`, `README.md` ("How the images are made")
