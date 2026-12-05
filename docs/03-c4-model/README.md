# C4 model: the LRU cache at four zoom levels

The C4 model (https://c4model.com) shows the architecture as a set of maps at different zoom levels: first the whole system, then its parts, then the parts inside one part. Each level answers a different question. These diagrams are the single source: [arc42](../02-arc42/README.md) links here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The system as one box, its users and the external systems it talks to | Everyone |
| 2 | [Container](02-container.md) | The runnable or stored parts (library, demo, tests, scripts, evidence files) and how they call each other | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the cache library | Developers |
| 4 | [Code](04-code.md) | The entities of the cache and their fields, only where it helps | Developers |
| + | [Deployment](05-deployment.md) | Where the parts run on a developer machine | Developers, reviewers |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

Legend: dark blue is a person, mid blue is the system, light blue is a container or component, grey is an external system. Arrows are labelled with what they do and how.

## Notation rules used here

1. Every element shows its name, its type in brackets, its technology and a one-line responsibility.
2. Every arrow points one way and has a verb-phrase label, with the protocol or mechanism in brackets.
3. Every diagram has a heading that gives its level and scope.
4. At most about 15 to 20 elements per diagram.
5. The same names are used on every level, in arc42, in the ADRs and in the RTM.
6. Only what the code shows. The clock and the subprocess calls are in the code. The deployment is the local developer machine, because the repo has no hosting configuration.

**Names used everywhere:** LRU Cache (system); Cache Library, Demo Program, Unit Test Suite, Screenshot Pipeline, Photo Verifier, Evidence Store, Make Targets (containers); Public API, Node Map, Linked List, Pointer Helpers, TTL Helpers, Stats Counters, FakeClock (components); Calling developer, Reviewer (people); Calling Python program, Operating system clock, Google Chrome, macOS tools, Pillow (external systems).
