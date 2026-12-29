# ADR-002. External derives in Blood 0.0.25

Accepted for store vintage `#e480e909`.

We compiled both derives in Pulse and consumed them in the separate CRUD package.
A field annotation such as `@pulse.Validate(min: 1, max: 100)` generates a
`Validator.require_range_i64` call. For strings use
`@pulse.Validate(non_empty: true)`. The generated method appends to the supplied
validator. Decode untrusted values into ordinary fields first and pass
`Page.check(raw)` to `check_refined` when using a named refinement. A refined
field decoded directly by `std.Json` can fail before the other fields are checked.

Declaring the deriver as `pulse.Problem` and its output as
`"impl http.Problem for {T}"` produces the same short implementation name twice.
For the probe enum `Missing`, `blood test -k 'deriver probe'` reported

```text
refused request: [load] rejected duplicate_definition: Problem_for_Missing (examples/crud_sqlite/src/derive_tests.blood) at examples/crud_sqlite/src/derive_tests.blood:6:1
```

A blanket `impl<T: Problem> http.Problem for T` also failed with
`[check] unsupported construct: bare_param_impl`. Use `@derive(pulse.HttpProblem)`
and `@pulse.HttpProblem(status: 404)` on each variant. This generates a real
`impl http.Problem` with an exhaustive match and rejects missing statuses and
codes outside 400–599. Keep handwritten implementations for custom details.
See [the cross-package test](../examples/crud_sqlite/src/derive_tests.blood).
