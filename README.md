# pulse

Minimal Blood-native web framework ergonomics layered on top of `anomalyco/blood`'s `pkg/http`.

Instead of reimplementing a radix router, HTTP server, or existing middleware, `pulse` builds directly on `pkg/http` and `@derive(http.Api)` compile-time route tables (see [docs/adr-001-router-effects.md](docs/adr-001-router-effects.md)).

## Packages

- `packages/pulse` — Accumulating field validation into RFC 9457 (`application/problem+json`) responses extending `http.ProblemDetails`, plus service-based auth guard (`Principal`, `AuthUser`, `AuthVerifier`, `AuthError`, `extract_bearer`, `authenticate`).
- `examples/crud_sqlite` — Small CRUD reference using `sql.Db` and `sql.sqlite.Memory` with deterministic tests, auth guard, and accumulating 422 validation errors.

## Verification

Tested with `blood 0.0.25 (store vintage #e480e909)`:

```sh
blood check
blood lint
blood test
```
