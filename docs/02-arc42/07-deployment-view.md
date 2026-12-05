# 7. Deployment view

This section says where the repo runs and how it is built and checked.

## Deployment

Not applicable: the repo is a library and a set of scripts. It has no server, no hosting target, no container image and no packaging metadata. Callers import `lru_cache.py` from their own code. The local layout is in [C4 deployment](../03-c4-model/05-deployment.md).

## Environment

- Python 3.9 or later. No other runtime is needed for the library, the demo or the tests.
- Pillow is needed only to run `scripts/capture_screenshots.py`.
- macOS is needed for the screenshot script to use the Terminal and `screencapture` paths. Headless Google Chrome is used as a fallback. It must be installed at the path set in the script.

## Ways to run the repo

```bash
python3 demo.py                    # demo: sections 1 to 3
python3 demo.py --section basic    # the assignment example only
python3 demo.py --section ttl      # the TTL demo only
python3 -m unittest -v             # the test suite
```

The Makefile wraps the same commands:

| Target | What it does |
|--------|--------------|
| `make demo` | Runs `demo.py` |
| `make test` | Runs the unit tests |
| `make test-all` | Runs the unit tests on each Python 3.9+ interpreter found, and fails if any fails |
| `make verify` | Runs the tests and `scripts/verify_photos.py` |
| `make shots` | Regenerates `photo/` with `scripts/capture_screenshots.py` (needs Pillow, macOS) |
| `make clean` | Removes cache folders, but not `photo/` |

The Makefile takes two variables: `PYTHON` (the interpreter, default `python3`) and `PYTHONS` (the list used by `test-all`). They are make variables, not environment variables.

## Environment variables

The library reads no environment variables. The scripts set `PYTHONHASHSEED=0` and `PYTHONDONTWRITEBYTECODE=1` only for the child processes they start, so output is repeatable. No variable in this repo holds a secret.

## Build and release

- No build step. The repo has no packaging file (no pyproject, setup script or requirements file).
- No CI configuration is tracked (no `.github/workflows` folder in `git ls-files`).
- The `.gitignore` file ignores Python bytecode caches, test caches, virtual environments and `.DS_Store`. It does not ignore `photo/`, which is a deliverable.

**Evidence:** `Makefile`, `README.md` ("Quick start"), `scripts/capture_screenshots.py`, `scripts/verify_photos.py`, `.gitignore`, `git ls-files`
