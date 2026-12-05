# 12. Glossary

This section defines the terms used in the code and in these docs, in alphabetical order.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. One file per significant decision, in [04-adr](../04-adr/README.md). |
| arc42 | The 12-section template for architecture documents. This folder. |
| C4 | The model of diagrams at four zoom levels. See [03-c4-model](../03-c4-model/README.md). |
| Differential test | A test that compares two implementations after each step of the same random operations. |
| Deadline | `expires_at`, the absolute clock time when an entry dies. |
| Eviction | Removing the LRU entry to make room for an insert. Counted in `evictions`. |
| Expired-but-resident | An entry past its deadline that has not been removed yet. `len()` counts it, and `in` does not. |
| FakeClock | A test clock whose time is set by hand. |
| Golden file | A text log in `photo/` that holds verbatim output. The demo must match it. |
| Hit | A `get` that finds a live entry. It increments `hits` and promotes the entry. |
| Invariant | A structural property that must hold after each public call, such as "the map size equals the node count". |
| LRU | Least Recently Used. The entry used longest ago is evicted first. |
| LRU end | The back of the list, before `tail`. `tail.prev` is the next eviction victim. |
| Lazy expiry | Removing an expired entry only when it is touched, or when an insert needs room. |
| Map | The `dict` (`_map`) from key to node. |
| Miss | A `get` that finds no live entry. It increments `misses` and returns the default. |
| MADR | Markdown Architectural Decision Records, the ADR format used here. |
| Monotonic clock | A clock that never goes backwards, `time.monotonic` by default. |
| MRU | Most Recently Used. The front of the list. `head.next` points to it. |
| Amortised O(1) | Constant time on average over a sequence. A single dict resize can take O(n). |
| Oracle | The independent reference model (`ReferenceLRU`, `ReferenceTTLCache`) used in differential tests. |
| Purge | `purge_expired()`, which removes every expired entry in one O(n) pass. |
| RTM | Requirements traceability matrix, in [05-rtm](../05-rtm/README.md). |
| Sentinel | A node that holds no data, used at each end of the list (`head`, `tail`). |
| Spec example | The assignment sequence of `put`, `get` and eviction, checked by `TestSpecExample`. |
| TTL | Time to live: seconds an entry is valid after its `put`. |
| Update | A `put` on a key that is already present. It never evicts. |
| Node (`_Node`) | One entry in the linked list, holding `key`, `value`, `prev`, `next` and `expires_at`. |

**Evidence:** `lru_cache.py`, `test_lru_cache.py`, `ARCHITECTURE.md`, `README.md`, `scripts/capture_screenshots.py`
