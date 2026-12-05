# C4 deployment: where the parts run

This diagram is supplementary. The repo is a library and a set of scripts, so there is no server or hosting target. This diagram shows the one place where the parts run: a developer machine. Production hosting is not applicable: the repo has no deployment files.

```mermaid
flowchart TB
    subgraph dev ["Developer machine [Deployment node: macOS or any system with Python 3.9+]"]
        libI["<b>Cache Library</b><br/>[Container: Python module]"]
        demoI["<b>Demo Program</b><br/>[Container: python3 demo.py]"]
        testI["<b>Unit Test Suite</b><br/>[Container: python3 -m unittest]"]
        shotsI["<b>Screenshot Pipeline</b><br/>[Container: make shots, macOS only]"]
        photoI[("<b>Evidence Store</b><br/>[Container: photo/ folder]")]
    end
    subgraph mac ["macOS [Deployment node: desktop OS]"]
        chromeI["<b>Google Chrome</b><br/>[External System: fixed path]"]
    end

    demoI -->|"Calls the cache in process<br/>[Python import]"| libI
    testI -->|"Calls the cache in process<br/>[Python import]"| libI
    shotsI -->|"Runs the demo and writes files<br/>[subprocess and file write]"| demoI
    shotsI -->|"Writes evidence to<br/>[file write]"| photoI
    shotsI -->|"Renders with<br/>[headless]"| chromeI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class libI,demoI,testI,shotsI c4container
    class photoI c4container
    class chromeI c4external
    style dev fill:none,stroke:#444444
    style mac fill:none,stroke:#444444
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer machine | Deployment node | Python 3.9 or later, optional Pillow | Where the library, demo and tests run |
| macOS | Deployment node | Desktop OS | Needed only for the screenshot pipeline's Terminal and Chrome paths |
| Google Chrome | External system | Headless Chrome, at the path set in the script | Renders screenshots (path B) |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Demo Program | Cache Library | Calls the cache in process | Python import |
| Unit Test Suite | Cache Library | Calls the cache in process | Python import |
| Screenshot Pipeline | Demo Program | Runs each shot | subprocess |
| Screenshot Pipeline | Evidence Store | Writes files | file write |
| Screenshot Pipeline | Google Chrome | Renders the output | headless |

**Evidence:** `Makefile` (targets), `README.md` ("Quick start", "Regenerating the screenshots"), `scripts/capture_screenshots.py` (`CHROME`), `.gitignore`. No Dockerfile, CI workflow or packaging file is tracked (`git ls-files`).
