# go-demo

A minimal calculator package used to exercise the Go CI workflow.

| File | Purpose |
|------|---------|
| `calc.go` | `Add`, `Sub`, `Mul`, `Div` |
| `calc_test.go` | Table-driven tests for the four operations |

Run it locally with:

```bash
go vet ./...
go test -cover ./...
```
