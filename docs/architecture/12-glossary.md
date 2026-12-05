# 12. Glossary

| Term | Meaning in this repo |
|------|----------------------|
| LRU | Least Recently Used. The entry used longest ago is evicted first. |
| MRU | Most Recently Used. The front of the list. `head.next` points to it. |
| LRU end | The back of the list, before `tail`. `tail.prev` is the next eviction victim. |
| Hit | A `get` that finds a live entry. It increments `hits` and promotes the entry. |
| Miss | A `get` that finds no live entry. It increments `misses` and returns the default. |
| Eviction | Removing the LRU entry to make room for an insert. Counted in `evictions`. |
| Update | A `put` on a key that is already present. It never evicts. |
| Sentinel | A node that holds no data, used at each end of the list (`head`, `tail`). |
| Node (`_Node`) | One entry in the linked list, holding `key`, `value`, `prev`, `next` and `expires_at`. |
| Map | The `dict` (`_map`) from key to node. |
| TTL | Time to live: seconds an entry is valid after its `put`. |
| Deadline | `expires_at`, the absolute clock time when an entry dies. |
| Lazy expiry | Removing an expired entry only when it is touched, or when an insert needs room. |
| Expired-but-resident | An entry past its deadline that has not been removed yet. `len()` counts it, and `in` does not. |
| Purge | `purge_expired()`, which removes every expired entry in one O(n) pass. |
| Monotonic clock | A clock that never goes backwards, `time.monotonic` by default. |
| FakeClock | A test clock whose time is set by hand. |
| Differential test | A test that compares two implementations after each step of the same random operations. |
| Oracle | The independent reference model (`ReferenceLRU`, `ReferenceTTLCache`) used in differential tests. |
| Invariant | A structural property that must hold after each public call, such as "the map size equals the node count". |
| Golden file | A text log in photo/ that holds verbatim output. The demo must match it. |
| Amortised O(1) | Constant time on average over a sequence. A single dict resize can take O(n). |
| Spec example | The assignment sequence of `put`, `get` and eviction, checked by `TestSpecExample`. |
