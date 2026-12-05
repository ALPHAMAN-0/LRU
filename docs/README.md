# Documentation index

These docs describe the LRU cache repo. They are written from the code, the README and the existing notes in the repo. They were written on 2026-12-05.

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/](architecture/README.md) | The architecture in the arc42 template, in 12 sections. Start with the [index](architecture/README.md). |
| [adr/](adr/README.md) | Architecture decision records, with the index and a blank template. |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Each requirement, its design, its code, its test and its status. |

The repo's own docs are outside this folder. They are the top-level `README.md`, `ARCHITECTURE.md`, `CLAUDE.md` and `TASK3.md`.

## Docs as code

- The docs live in the repo, next to the code they describe.
- They are Markdown, with Mermaid diagrams that render on GitHub.
- A change to the code and the docs that describe it goes in the same pull request.
- A new architectural decision gets a new ADR. An accepted ADR is never rewritten. Supersede it with a new one.
- The traceability matrix gets a row for every new requirement.
- Paths in backticks must exist in the repo. Links between docs are relative.
