# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    Quality["Quality of the LRU cache"] --> Correctness["Correctness"]
    Correctness --> Order["Exact LRU order and return values"]
    Correctness --> Expiry["Exact TTL boundary"]
    Quality --> Perf["Performance"]
    Perf --> Amortised["O(1) amortised get and put"]
    Quality --> Maint["Maintainability and checkability"]
    Maint --> Determinism["Deterministic demo and tests"]
    Maint --> Portability["Python 3.9+ and standard library only"]
```

## Quality scenarios

| ID | Quality | Scenario | Measure | Evidence |
|----|---------|----------|---------|----------|
| QS-01 | Correctness | A random mix of 50,000 `get`, `put` and `peek` calls runs with capacity 16. | Each return value matches the `OrderedDict` model. The full order is compared every 100 operations and at the end. | `test_lru_cache.py` (TestDifferentialAgainstReferenceModel, test_deep_random_run_matches_reference_model) |
| QS-02 | Correctness | An entry with TTL 5.0 is read at t=4.9 and at t=5.0. | 4.9 returns the value. 5.0 returns `-1`. | `test_lru_cache.py` (TestTTL, TestDemoContract) |
| QS-03 | Performance | Capacity grows 100 times, from 1,000 to 100,000, and each operation runs. | The time per operation stays about flat. | Manual only: `demo.py --section perf`. Not an automated test. |
| QS-04 | Checkability | `demo.py` runs twice. | The two outputs are identical, and no line is wider than 80 columns. | `test_lru_cache.py` (TestDemoContract) |
| QS-05 | Portability | The suite runs on each Python 3.9+ interpreter found. | No failures. | `Makefile` target `test-all`. The README reports green runs on 3.9, 3.13 and 3.14. These were not re-run for this document. |

## Notes

- QS-03 is the only performance claim. `TestScale` checks correctness over 200,000 operations, but it does not check time.
- The README says that per-operation cost stays flat. The demo prints that absolute numbers depend on the machine.
