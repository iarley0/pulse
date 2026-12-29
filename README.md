# Pulse

Pulse adds typed HTTP extractors, accumulating validation, middleware and
zero-socket tests to Blood 0.0.25. Routes use `http.RouterBuilder` and
`http.App` directly. [ADR-001](docs/adr-001-router-effects.md) explains the
routing and effect model.

## Run the SQLite example

From the repository root, start the example with a fresh local bearer token.
It binds to `127.0.0.1:8080` and creates `items.sqlite` in the example directory.
Set `PULSE_PORT` or `PULSE_DB` to override those defaults. An empty or invalid
`PULSE_TOKEN` prevents startup.

```sh
cd examples/crud_sqlite
blood build
export PULSE_TOKEN="$(openssl rand -hex 24)"
./main &
server_pid=$!
```

Use the same shell for the requests. Reads are public. POST, PATCH and DELETE
require the bearer token. Prices are integer cents.

```sh
base=http://127.0.0.1:8080
auth="Authorization: Bearer $PULSE_TOKEN"
curl -i "$base/health"
curl -i -H "$auth" -H 'Content-Type: application/json' \
  -d '{"slug":"widget","name":"Widget","price_cents":1200}' "$base/v1/items"
curl -i "$base/v1/items?page=1&page_size=20"
curl -i "$base/v1/items/widget"
curl -i -X PATCH -H "$auth" -H 'Content-Type: application/json' \
  -d '{"price_cents":999}' "$base/v1/items/widget"
curl -i -X DELETE -H "$auth" "$base/v1/items/widget"
kill -TERM "$server_pid"
wait "$server_pid"
```

The list is a JSON array ordered by ID. Pages start at 1 and the page size
defaults to 20 with a maximum of 100. PATCH accepts any nonempty subset of
`slug`, `name` and `price_cents`. Renaming to an existing slug returns 409
and rolls back the entire update. The example limits request bodies to 16 KiB.

## Package API

Blood exports public definitions across files. New APIs use `pulse.*`. The
original validator and auth services retain their existing names.

| Module | Public entry points |
| --- | --- |
| [validation](packages/pulse/src/validation.blood) | `Validator`, `FieldError`, `ValidationProblem` and `check_refined(mut v, field, code, message, Page.check(raw))` accumulate failures before returning a single 422. |
| [auth](packages/pulse/src/auth.blood) | `AuthVerifier`, `AuthUser`, `Principal`, `authenticate` and `pulse.authorize(req)` guard handlers. The example uses `AuthVerifier.Static`. |
| [extract](packages/pulse/src/extract.blood) | `extract_query_map` and `extract_form_map` strictly decode repeated pairs into `std.SecureMap<str, Vec<str>>` using `std.sys.Random`. `extract_header` requires a case-insensitive header. `extract_valid_json<T>` requires JSON, preserves parser answers and runs the validator. |
| [derive](packages/pulse/src/derive.blood) | `@derive(pulse.Validate)` generates field checks. `@derive(pulse.HttpProblem)` generates an exhaustive `http.Problem` implementation. [ADR-002](docs/adr-002-derive-capabilities.md) documents the naming constraint. |
| [middleware](packages/pulse/src/mw_core.blood) | `Stack(Middleware {})` wraps an `http.App`. `nest` registers prefixed routes. `in_group` checks a matched template on segment boundaries. |
| [testing](packages/pulse/src/testing.blood) | `TestClient {}` uses `http.Call.Loopback` inside `send()`. `TestResponse` checks status, headers, JSON and problems. |
| [server](packages/pulse/src/server.blood) | `serve(ServerConfig {})` opens an IPv4 HTTP listener, applies body and time limits, and drains connections on SIGINT or SIGTERM. |

Extractors fail with `http.Answered`. Return `answer` unchanged to preserve
the RFC 9457 body and status. Use `query_str`, `query_i64`, `query_u16` or
`query_bool` for scalar values. A third argument such as `.Some(20)` supplies
a default for an absent parameter. Repeated or invalid scalars fail with 422.
Use `query_value<u32>` for other `http.ParamValue` types.

## Middleware

Wire `pulse.Stack(policy)` after the base app in a `provide` block. The stack
sees unmatched requests and preserves `405 Allow`. For a route-specific policy, use
`pulse.Group("/v1", policy)` to wrap only matched templates under that prefix.
Keep preflight handling on the global stack. The [example](examples/crud_sqlite/src/main.blood) uses
`pulse.pipeline` with the same policy in an app layer.

- `request_id` accepts 1–128 visible ASCII bytes or generates 16 random bytes
  encoded as hex. The stack provides `RequestId` to the logger and echoes the ID.
- `structured_log` uses `std.sys.Clock` and `LogSink` to record method, route
  template, status, elapsed milliseconds and request ID. Unmatched paths are
  logged as `<unmatched>`. Use `LogSink.Memory` in tests.
- `body_limit` checks both declared and buffered bytes before decoding.
  `timeout` runs the inner app in a task scope and returns 504 on expiry.
  Cancellation is cooperative. The worker owns a copy of the request.
- [CORS and compression](packages/pulse/src/mw_headers.blood) use an explicit
  origin list and allowed methods and headers. The example permits
  `http://localhost:3000`. Compression respects quality weights, prefers zstd
  on ties and falls back to gzip. The default threshold is 1024 bytes.
  Encoded responses are skipped and eligible responses vary on Accept-Encoding.
- `forwarded_headers(req, direct_ip, trusted_proxies)` resolves `PeerInfo`
  only for an explicitly trusted peer. It walks X-Forwarded-For from the right
  and stops at the first untrusted address.

## Tests and model checking

Inside the example package, a request can use the same app with an isolated
database and deterministic services.

```blood
test "public health" {
    let user = Principal { subject: "demo", role: "editor" }
    provide { std.sys.Clock.Fixed, std.sys.Random.Fixed, std.tasks.Tasks.Deterministic,
        pulse.LogSink.Memory, sql.sqlite.Memory, AuthVerifier.Static("test", user), ItemsApp } {
        init_schema()?
        let client = pulse.TestClient {}
        let reply = client.get("/health").header("X-Request-Id", "abc")?.send()?
        reply.assert_status(200)
        reply.assert_header("X-Request-Id", "abc")
        assert reply.assert_json<Health>()?.timestamp_ns == 0
    }
}
```

The [finite model](packages/pulse/src/verify_tests.blood) dispatches 27 cases
covering matched routes, 404 and 405, three credential states and three sizes
around the body limit. It checks guard execution, parser entry and middleware
order. The test requires a `Proved` verdict over the entire modeled space.

```blood
let spec = verify.spec<PipelineModel, Option<Observation>, RequestCase>(PipelineModel {})
let result = spec.try_explore(verify.ExploreOptions {})
result.verdict.assert_proved()
```

Run the workspace checks and five benchmarks from the repository root.

```sh
blood check
blood lint
blood test
(cd examples/crud_sqlite && blood build)
blood bench
```

## Deployment

**Terminate TLS at Traefik, Caddy or nginx.** Keep the HTTP listener private
and configure the proxy to replace untrusted forwarding headers. Pulse does
not terminate TLS. Blood 0.0.25 is pre-alpha.

Blood's `http.App` does not expose the TCP peer address. The built-in server
therefore leaves forwarding headers untrusted. When your transport provides
the actual peer IP, call `config.peer_info(req, direct_ip)` to use
`ServerConfig.trusted_proxies`. Never take `direct_ip` from a request header.
