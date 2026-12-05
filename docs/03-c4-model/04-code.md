# C4 Level 4: Code, the core entities of the cache

This diagram shows the few classes that hold the cache state. It is for developers who change the pointer code. Only the fields the code has are shown.

```mermaid
classDiagram
    class LRUCache {
        +int capacity
        +float default_ttl
        -dict _map
        -_Node _head
        -_Node _tail
        -int _hits
        -int _misses
        -int _evictions
        -int _expirations
        +get(key, default)
        +put(key, value, ttl)
        +peek(key, default)
    }
    class _Node {
        +key
        +value
        +_Node prev
        +_Node next
        +float expires_at
    }
    class CacheStats {
        +int hits
        +int misses
        +int evictions
        +int expirations
        +int size
        +int capacity
        +float hit_rate
    }
    class FakeClock {
        -float _t
        +advance(seconds)
        +set(seconds)
    }
    LRUCache "1" *-- "0..*" _Node : map holds, by key
    LRUCache "1" --> "1" _Node : head and tail sentinels
    LRUCache ..> CacheStats : returns snapshot
    FakeClock ..> LRUCache : supplies time_fn
```

**Notes**

- `_Node` has five slots (`__slots__`): `key`, `value`, `prev`, `next`, `expires_at`. The `prev` and `next` pointers link the entries in recency order.
- The `dict` `_map` holds each key once and points at its node. The node holds the key too, so eviction needs no search.
- `head` and `tail` are `_Node` objects with no data. They are never in `_map`.
- This is not a database model: there is no persistence, so there is no schema or migration.

**Evidence:** `lru_cache.py` (`_Node`, `LRUCache.__init__`, `CacheStats`, `FakeClock`), `ARCHITECTURE.md` ("The shape")
