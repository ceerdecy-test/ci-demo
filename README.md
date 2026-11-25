# ci-demo

Three tiny calculator projects (Go / Python / JavaScript), each with its own
GitHub Actions workflow, to exercise CI on a self-hosted runner.

Jobs run on `runs-on: novita-ubuntu-24.04`. Each job starts in a fresh
Novita Sandbox, checks out the code, installs its toolchain with the standard
`actions/setup-*` actions, then runs lint and tests like on any other runner.

| Dir            | Lint                            | Test                   | Workflow                       |
|----------------|---------------------------------|------------------------|--------------------------------|
| `go-demo/`     | gofmt, go vet, staticcheck      | `go test -cover`       | `.github/workflows/go.yml`     |
| `python-demo/` | ruff check, ruff format --check | `pytest` (3.10–3.12)   | `.github/workflows/python.yml` |
| `js-demo/`     | eslint                          | `node --test` (20, 22) | `.github/workflows/js.yml`     |

Each workflow only triggers when its own directory (or its workflow file)
changes.

## Run locally

```bash
# Go
cd go-demo && go vet ./... && go test -cover ./...

# Python
cd python-demo && uv sync --extra dev && uv run pytest

# JavaScript
cd js-demo && npm ci && npm run lint && npm test
```
