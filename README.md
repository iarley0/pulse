# pulse

Minimal Blood-native web framework ergonomics layered on top of `anomalyco/blood`'s `pkg/http`.

Instead of reimplementing a radix router, HTTP server, or existing middleware, `pulse` builds directly on `pkg/http` using `http.RouterBuilder` / `http.App` (see [docs/adr-001-router-effects.md](docs/adr-001-router-effects.md) for why `http.App` is used instead of `@derive(http.Api)`).

## Packages

- `packages/pulse` — Accumulating field validation into RFC 9457 (`application/problem+json`, `"type"` + `"errors"`) responses extending `http.ProblemDetails`, plus service-based auth guard (`Principal`, `AuthUser`, `AuthVerifier`, `AuthError`, `extract_bearer`, `authenticate_token`, `authenticate`, static layers using `std.crypto.ct_eq`).
- `examples/crud_sqlite` — Small CRUD reference using `http.RouterBuilder` / `http.App`, `sql.Db` (`begin(.Immediate)` / `commit` / `rollback`), and `sql.sqlite.Memory` with deterministic `http.Call.Loopback` tests covering `200`, `201`, `204`, `401`, `404`, `405`, `409`, and accumulated `422`.

## Verification

Tested with `blood 0.0.25 (store vintage #e480e909)`:

```sh
blood check
blood lint
blood test
(cd examples/crud_sqlite && blood build)
```
