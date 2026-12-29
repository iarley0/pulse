# ADR-001: Router Effects and Building on `pkg/http` (`RouterBuilder` / `http.App`)

- **Status:** Accepted
- **Date:** 2026-12-28
- **Toolchain:** `blood 0.0.25 (store vintage #e480e909)`

## Context

The initial pre-alpha specification proposed a custom `ax_router` storing heterogeneous handler functions in a runtime radix tree, contingent on a stage-0 compiler probe to check whether Blood allows storing closures with polymorphic `needs` rows inside a `Router` struct.

## Probe

Tested storing `fn handler_a() -> u64 needs { AuthUser }` and `fn handler_b() -> u64 needs { Clock }` inside:

```blood
pub struct Route {
    pub path: str
    pub handler: () -> u64
}
```

Result of `blood check`:

```text
[contract] unsupported closure: a closure or function can be stored or returned only as a `fn(T) -> R`, and only if it captures nothing: `let f: fn(u64) -> u64 = { x => x + 1 }`. A closure that captures goes straight into a call whose parameter is written `f: T -> R`, without `move` or `mut`. If it moves a captured value, let it move a `.clone()`, or move the value outside the closure. Wrap a generic function: `{ x => my_fn(x) }` (Route) (in src/lib.blood:9:1)
error: 1 definition(s) refused
```

## Decision

1. **Build directly on `anomalyco/blood` `pkg/http`** instead of reimplementing `ax_router`/radix, `ax_server`, or existing HTTP middleware.
2. **Use `http.RouterBuilder` / `http.App` directly** (rather than `@derive(http.Api)` macro generation) for `examples/crud_sqlite`. `ItemsApp` registers routes explicitly via `b.add(...)`, checks `http.unmatched_response(req)` for `405` + `Allow`, preserves `http.Answered.answer` on malformed JSON, and returns custom RFC 9457 `ValidationProblem` payloads (`application/problem+json` with `"type"` and `"errors"`) that `@derive(http.Api)` cannot express cleanly.
3. **Scope Pulse to the missing Axum-inspired ergonomics** on top of `pkg/http`:
   - Accumulating field validation into RFC 9457 (`application/problem+json`) responses extending `http.ProblemDetails`.
   - Service-based auth guard (`service` / `needs` / `provide`) using `std.crypto.ct_eq` and syntax checks rejecting whitespace/control bytes.
   - Reference `sql.sqlite` CRUD example using `sql.sqlite.Memory`, immediate write transactions, strict row decoding, and deterministic zero-socket tests via `http.Call.Loopback`, `std.sys.Clock.Fixed`, and `std.Tape`.

## Consequences

- Zero duplicate router, server, or middleware code.
- Zero `allow_ffi` and zero `std.Unsafe`.
- Static compile-time guarantees for `needs { AuthUser }` and effect wiring.
- Explicit control over `405`/`Allow`, `http.Answered`, and RFC 9457 `ValidationProblem` serialization.
