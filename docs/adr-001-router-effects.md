# ADR-001: Router Effects and Building on `pkg/http`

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
2. **Use compile-time route tables (`@derive(http.Api)` / `http.ApiTable`)** for dispatch. Each endpoint preserves its static `needs { ... }` row, so guards like `needs { AuthUser }` are enforced by the compiler without runtime closure erasure.
3. **Scope Pulse to the missing Axum-inspired ergonomics** on top of `pkg/http`:
   - Accumulating refinement/field validation into RFC 9457 (`application/problem+json`) responses extending `http.ProblemDetails`.
   - Service-based auth guard (`service` / `needs` / `provide`) composing cleanly with `pkg/http`.
   - Reference `sql.sqlite` CRUD example using `sql.sqlite.Memory` for deterministic zero-socket tests via `http.Call.Loopback`, `std.sys.Clock.Fixed`, `std.Tape`, and `verify.spec`.

## Consequences

- Zero duplicate router, server, or middleware code.
- Zero `allow_ffi` and zero `std.Unsafe`.
- Static compile-time guarantees for `needs { AuthUser }` and effect wiring.
