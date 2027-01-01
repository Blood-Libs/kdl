# kdl

Pure Blood (`v0.0.26`) parser, format-preserving AST, roundtrip serializer, autoformatter, and KQL query engine for the **[KDL Document Language](https://kdl.dev)** (v2.0.0 default + v1.0.0 compatibility and auto-detection).

- **100% pure Blood:** `caps: []`, `deps: []`, `0 unsafe`, zero FFI — runs identically on native, BIR VM, and `wasm32-unknown-unknown`.
- **Full KDL v2.0.0 compliance:** passes all **321 / 321** official KDL v2.0.0 spec test cases (233 valid documents verified against `expected_kdl`, byte-for-byte format-preserving roundtrip, and semantic roundtrip + 87 invalid documents rejected + 128-bit `hex.kdl`).
- **Exact 128-bit signed integers:** zero-allocation `@derive(Copy)` `kdl.Int128` covering `-2^127..=2^127-1` across decimal, hex (`0x`), octal (`0o`), and binary (`0b`).
- **Format-preserving editing:** preserves comments, slashdashes, BOM, whitespace, indentation, and raw literal spellings on roundtrip via `kdl.to_string(doc)`.
- **Built-in KQL Query Engine:** CSS-selector-style queries (`>`, `>>`, `+`, `++`, `,`, `top()`, `scope()`, `(type)`, `()`, `[]`, `[prop]`, `[prop=val]`, `[val(i) op v]`, `[arg(i) op v]`, `[type() op s]`).
- **Performance-first & hardened:** direct `[u8]` scanner with 256-byte ASCII LUT, `std.text.Builder` output, `std.SecureMap` for HashDoS-safe property maps, and `MAX_DEPTH = 128` anti-DoS cap on nested blocks and block comments.

## Install

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/kdl/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/kdl/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/kdl@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/kdl/](https://blood-libs.github.io/kdl/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.406 ms | 10.952 ms | **Blood 26.99× faster** |
| WASM32 `Oz` gz | 57.7 KiB | 84.6 KiB | -32% |
| Native ELF / RSS | 293.4 KiB / 1972 KiB | 592.5 KiB / 2448 KiB | -50% ELF |
| LLVM Tests | 29/29 passed (1.52s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

## Quick Start

### Parse, inspect, edit, and roundtrip (KDL v2.0.0)

```blood
let src: str = """
// Application configuration
(service)server host="0.0.0.0" port=(u16)8080 tls=#true {
    route "/health" timeout=2.5
    route "/api" timeout=10.0
}
"""

let doc: kdl.KdlDocument = kdl.parse(src)?
let .Some(srv) = doc.get("server") else { return }
assert srv.ty_str() == .Some("service")
assert srv.prop("port") == .Some(kdl.KdlValue.int(8080i64))

// Byte-for-byte format-preserving roundtrip (keeps comments and formatting)
assert kdl.to_string(doc) == src

// Canonical v2.0.0 pretty-printing
let clean: str = kdl.format(doc)
assert kdl.parse(clean)? == doc
```

### Build a document programmatically

```blood
let doc: kdl.KdlDocument = kdl.KdlDocument.new()
let node: kdl.KdlNode = kdl.KdlNode.with_ty("cfg", "database")
node.push_arg(kdl.KdlValue.string("primary"))
node.push_prop("pool", kdl.KdlValue.int(16i64))
node.push_prop("ssl", kdl.KdlValue.bool(true))
doc.push(move node)

let text: str = kdl.format(doc)
// (cfg)database primary pool=16 ssl=#true
```

### KDL v1.0.0 and automatic version detection

```blood
// Explicit v1.0.0 parsing
let v1_doc: kdl.KdlDocument = kdl.parse_v1("flag true\nraw r#\"hello\"#\n")?

// Auto-detection via `/- kdl-version 1|2` header or v2 -> v1 fallback
let (doc, version): (kdl.KdlDocument, kdl.KdlVersion) =
    kdl.parse_auto("/- kdl-version 1\nitem \"hello\" true\n")?
assert version == .V1

// Convert between v2 and v1 syntax
let as_v1: str = kdl.to_v1_string(doc)
let as_v2: str = kdl.format(doc)
```

### Query with KQL

```blood
let doc: kdl.KdlDocument = kdl.parse(
    "cluster {\n    (web)node \"edge\" 12 env=prod\n    (worker)node \"jobs\" 4 env=staging\n}\n"
)?

// Descendant + type + positional arg comparison
let prod: Vec<kdl.KdlNode> = doc.query_all("cluster >> (web)node[val(1) > 10]")?
assert prod.len() == 1u64
assert doc.query_get_prop("node[env=\"prod\"]", "env")? == .Some(kdl.KdlValue.string("prod"))
```

## Parity Matrix vs `kdl-org/kdl-rs` (`v6.7.1`)

| Feature Area | `kdl-rs` `v6.7.1` | `Blood-Libs/kdl` `v0.1.0` | Notes |
|---|---|---|---|
| KDL v2.0.0 full grammar (nodes, args, props, children, `;`, esclines) | Yes | Yes | 321 / 321 official spec tests pass |
| Unicode whitespace (18 chars), 8 newlines, initial BOM, disallowed codepoints | Yes | Yes | Enforced strictly everywhere incl. `U+007F` & bidi controls |
| Line `//`, nested block `/* /* */ */`, slashdash `/-` (nodes, entries, children) | Yes | Yes | Full nesting cap `MAX_DEPTH = 128` |
| Strings: bare ident, quoted + escapes (`\s`, `\u{...}`, `\<ws>`), `"""` dedent, `#"..."#` & `#"""..."""#` | Yes | Yes | Exact closing-line prefix dedent & ws-escape handling |
| Numbers: `i128` dec/hex/oct/bin with `_`, `f64`, `#inf`, `#-inf`, `#nan` | Yes (`i128`) | Yes (`Int128`) | Zero-alloc 128-bit two's complement + shortest roundtrip `f64` |
| Type annotations `(type)` with v2 spaces/comments | Yes | Yes | On nodes, arguments, and property values |
| Duplicate properties (preserved on roundtrip, last wins on lookup) | Yes | Yes | `node.prop(k)` returns rightmost; `dedupe_props` available |
| Format-preserving roundtrip (`to_string`) & autoformat (`format`, `format_with`) | Yes | Yes | Byte-for-byte roundtrip verified across all 233 valid spec fixtures |
| KDL v1.0.0 parser (`parse_v1`) + auto-detect (`detect_version`, `parse_auto`) | Feature-gated | Built-in | Supports `/- kdl-version 1/2`, `r#"..."#`, bare `true`/`false`/`null`, `\/` |
| v1 serialization (`to_v1_string`, `FormatOptions.v1()`) | Feature-gated | Built-in | Emits v1 keywords and quoted string values |
| KQL query engine (`query`, `query_all`, `parse_query`, `top()`, `scope()`) | Disabled in v6.7 | Built-in | Full backtracking on `>`, `>>`, `+`, `++`, `,`, `val()`, `arg()`, `prop()`, `type()` |
| `serde` derive / automatic struct deserialization | Optional (`serde`) | Not in v0.1 | Use AST accessors or KQL queries |
| Multi-error recovery (`miette` diagnostics) | Yes | Fail-fast single error | Returns structured `KdlError` with `ErrorKind`, `Span`, 1-based `line`/`col`, message, help |

## Known Limitations

- **Single fail-fast error:** `parse` / `parse_v1` / `parse_query` report the first syntax error encountered (with exact byte `Span`, 1-based `line` and `col`, `ErrorKind`, message, and optional help text) rather than attempting multi-error recovery.
- **No reflection/serde macro deserialization:** map KDL nodes to domain structs via the ergonomic AST accessors (`doc.get`, `doc.get_arg`, `node.arg`, `node.prop`, `node.props_map`) or KQL queries.
- **KDL v1 non-finite floats:** KDL v1.0.0 has no `#inf`, `#-inf`, or `#nan` keywords; `to_v1_string` serializes non-finite floats as quoted strings (`"#inf"`, `"#-inf"`, `"#nan"`) to keep the output valid KDL v1.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `kdl-org/kdl-rs` 6.7.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`5023381175975484662`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Parse 30 realistic KDL v2.0.0 configuration documents (54 KiB: nested blocks, type annotations, nested comments, slashdashes, raw/multiline strings, hex/oct/bin integers), recursively walk every node/entry/value, and verify exact byte-for-byte format-preserving `to_string()` roundtrip.

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.406 ms/call | 10.952 ms/call | **Blood 26.99× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1972 KiB | 2448 KiB | -19% |
| **Native ELF binary** (stripped release) | 293.4 KiB | 592.5 KiB | -50% |
| **Release build time** (cold) | 3.3s | 8.4s | 2.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.893 ms/call | 20.030 ms/call | **Blood 22.44× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 163.3 KiB / **67.0 KiB** | 315.7 KiB / 116.5 KiB | -43% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 109.6 KiB / **57.7 KiB** | 199.1 KiB / 84.6 KiB | -32% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=29 executed=29 passed=29 failed=0 skipped=0 refused=0` (1.52s) | — | 0 failed, 0 refused |

> **Honest note:** Direct byte-level scanning with a 256B LUT and format-preserving AST makes Blood **26.99× faster than `kdl-rs` natively** (`0.406 ms` vs `10.952 ms`) and **22.44× faster in WASM32** — while passing 321/321 official KDL v2.0.0 spec tests + v1.0.0 + KQL, with -50% ELF, -32% `Oz` gzipped WASM, and -19% RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Licensed under the **Apache License, Version 2.0** ([`LICENSE`](./LICENSE)).
See [`NOTICE.md`](./NOTICE.md) for upstream attribution (`kdl-org/kdl-rs` `v6.7.1`, commit `443af89348ed63c2392f95eb1985211e77983de3`, and the official KDL specification test suite).
