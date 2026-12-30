# kdl

Pure Blood (`v0.0.26`) parser, format-preserving AST, roundtrip serializer, autoformatter, and KQL query engine for the **[KDL Document Language](https://kdl.dev)** (v2.0.0 default + v1.0.0 compatibility and auto-detection).

- **100% pure Blood:** `caps: []`, `deps: []`, `0 unsafe`, zero FFI — runs identically on native, BIR VM, and `wasm32-unknown-unknown`.
- **Full KDL v2.0.0 compliance:** passes all **321 / 321** official KDL v2.0.0 spec test cases (233 valid documents verified against `expected_kdl`, byte-for-byte format-preserving roundtrip, and semantic roundtrip + 87 invalid documents rejected + 128-bit `hex.kdl`).
- **Exact 128-bit signed integers:** zero-allocation `@derive(Copy)` `kdl.Int128` covering `-2^127..=2^127-1` across decimal, hex (`0x`), octal (`0o`), and binary (`0b`).
- **Format-preserving editing:** preserves comments, slashdashes, BOM, whitespace, indentation, and raw literal spellings on roundtrip via `kdl.to_string(doc)`.
- **Built-in KQL Query Engine:** CSS-selector-style queries (`>`, `>>`, `+`, `++`, `,`, `top()`, `scope()`, `(type)`, `()`, `[]`, `[prop]`, `[prop=val]`, `[val(i) op v]`, `[arg(i) op v]`, `[type() op s]`).
- **Performance-first & hardened:** direct `[u8]` scanner with 256-byte ASCII LUT, `std.text.Builder` output, `std.SecureMap` for HashDoS-safe property maps, and `MAX_DEPTH = 128` anti-DoS cap on nested blocks and block comments.

## Install

<!-- blood-libs:install:start -->
```sh
blood pkg add github:Blood-Libs/kdl@v0.1.0
```
<!-- blood-libs:install:end -->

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

## Credits & License

Licensed under the **Apache License, Version 2.0** ([`LICENSE`](./LICENSE)).
See [`NOTICE.md`](./NOTICE.md) for upstream attribution (`kdl-org/kdl-rs` `v6.7.1`, commit `443af89348ed63c2392f95eb1985211e77983de3`, and the official KDL specification test suite).
