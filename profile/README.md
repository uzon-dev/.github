<div align="center">

# UZON

**A typed configuration language that reads as data at the simple end
and scales to a composed, imported system at the other —
in one grammar, one type system, one evaluator.**

[Specification](https://github.com/uzon-dev/spec) ·
[Conformance suite](https://github.com/uzon-dev/conformance) ·
[uzon.dev](https://uzon.dev)

</div>

---

## What UZON is

UZON is a configuration language — not a data format and not a full programming language. It sits in the space between JSON/TOML/YAML and Jsonnet/CUE/Dhall, with a deliberate set of trade-offs:

- **Typed.** Sized integers `i{N}` / `u{N}` for any width `0 ≤ N ≤ 65535`, IEEE floats (`f16`, `f32`, `f64`, `f80`, `f128`), strings, booleans, `null`, tuples, lists, structs, enums, unions, tagged unions, and first-class functions.
- **Total.** No recursion, no loops. Every well-formed document terminates in bounded time; cycles in the dependency DAG are rejected statically.
- **Pure.** The only external inputs are file imports and `env` reads. Both are explicit in source.
- **Deterministic.** Field order is preserved. Evaluation order is specified. The same document behaves identically across conforming implementations.
- **Readable.** English keywords (`is`, `are`, `as`, `to`, `with`, `plus`, `or else`, `when`, `then`, `else`) so a document reads as the sentences that describe it.

```uzon
name    is "Star Observatory"
region  is env.REGION or else "us-west-2"

Mode    is enum dev, staging, prod
mode    is staging as Mode

Telescope is struct {
    aperture_mm     is 0 as u16
    focal_ratio     is 0.0
    focal_length_mm is 0.0
}

base    is { aperture_mm is 200 as u16, focal_ratio is 8.0, focal_length_mm is 1600.0 } as Telescope
primary is base with { aperture_mm is 400 as u16, focal_length_mm is 3200.0 }

targets are "Andromeda", "Orion Nebula", "Crab Nebula" as [string]
```

---

## Repositories

| Repository | What it is |
| --- | --- |
| [**spec**](https://github.com/uzon-dev/spec) | The normative language specification — lexical structure, type system, EBNF grammar, conformance levels, error classification. |
| [**conformance**](https://github.com/uzon-dev/conformance) | Shared test suite every implementation runs against: valid and invalid parse cases, evaluation pairs, and roundtrip fixtures. |
| [**uzon-python**](https://github.com/uzon-dev/uzon-python) | Python 3.10+ implementation. `pip install uzon`. |
| [**uzon-typescript**](https://github.com/uzon-dev/uzon-typescript) | TypeScript / JavaScript implementation. `npm install @uzon/uzon`. |
| [**uzon-rust**](https://github.com/uzon-dev/uzon-rust) | Rust implementation with `serde` integration. `cargo add uzon`. |
| [**uzon-go**](https://github.com/uzon-dev/uzon-go) | Go 1.25+ implementation, reflection-based marshal/unmarshal. `go get github.com/uzon-dev/uzon-go`. |
| [**uzon-zig**](https://github.com/uzon-dev/uzon-zig) | Zig 0.14+ implementation with comptime deserialization. `zig fetch --save git+https://github.com/uzon-dev/uzon-zig`. |

Every implementation targets the same specification and passes the same conformance suite. Their surface APIs intentionally differ to match each host language's idioms — Python dicts, Rust `Result`, Go `(value, ok)` pairs, Zig arena-based parsing, TypeScript property access.

---

## Why UZON exists

Real configuration rarely stays small. A service starts as a handful of keys and grows into typed schemas, environment-derived overrides, per-deployment overlays, and shared imports. JSON and TOML have no way to express any of that inside the format, so the moment a project needs a branch, a typed default, or a reusable fragment, authors leave the format and glue together templating engines, schema validators, and merge scripts.

UZON keeps every one of those capabilities — comments, environment variables, conditionals, arithmetic, schema validation, composition with `with` and `plus`, file imports, functions — inside a single grammar processed by a single evaluator. The document that begins as three lines of bindings and the one that ends as ten thousand lines of typed, composed, imported definitions are the same language.

And because the evaluator is total and pure, you can trust the output: no hangs, no network fetches, no order-dependent surprises.

---

## Status

UZON is **pre-release** — the specification is at **v0.10** and breaking changes are possible before v1.0. Implementations track the same version. Feedback on the spec and the language design is welcome through issues on [`spec`](https://github.com/uzon-dev/spec/issues).

---

## License

- The specification is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Implementations are licensed under MIT. See each repository for details.
