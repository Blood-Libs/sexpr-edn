# sexpr_edn

Pure Blood (`v0.0.26`) parser, AST, zero-allocation validator, compact & pretty printer, and JSON bridge for **three Lisp-family data formats** in one zero-dependency library:

1. **S-Expressions (`sexpr.blood`)** — Scheme R7RS, Common Lisp, and Emacs Lisp dialects (modeled on [`rotty/lexpr-rs`](https://github.com/rotty/lexpr-rs)).
2. **Rivest Canonical S-Expressions (`csexp.blood`)** — SPKI / GnuPG binary canonical format, `{Base64}` transport format, advanced human-readable format, and an iterative `@budget(max_heap_allocs: 0)` validator.
3. **Clojure EDN (`edn.blood`)** — 100% [`edn-format/edn`](https://github.com/edn-format/edn) specification compliance (informed by [`naomijub/edn-rs`](https://github.com/naomijub/edn-rs)) plus bidirectional `edn_to_json` / `json_to_edn` conversion.

- **100% pure Blood:** `caps: []`, `deps: []`, `0 unsafe`, zero FFI — runs identically on native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Performance-first from day 1:** 256-byte O(1) classification LUTs (`SEXPR_LUT`, `EDN_LUT`, `CSEXP_LUT`), SIMD byte search (`std.bytes.find_byte` / `find_byte2`) in comments and escape-free string fast-paths, single-allocation pre-sized canonical `csexp_encode`, direct `std.text.Builder` printers, and verified `@budget(max_heap_allocs: 0)` `csexp_validate`.

## Install

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/sexpr-edn/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/sexpr-edn/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/sexpr-edn@v0.1.0 --name sexpr_edn`
> **Docs & Benchmarks:** [blood-libs.github.io/sexpr-edn/](https://blood-libs.github.io/sexpr-edn/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.323 ms | 0.675 ms | **Blood 2.09× faster** |
| WASM32 `Oz` gz | 47.5 KiB | 74.9 KiB | -37% |
| Native ELF / RSS | 282.1 KiB / 1640 KiB | 484.6 KiB / 2032 KiB | -42% ELF |
| LLVM Tests | 30/30 passed (1.04s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

## Quick Start

### 1. S-Expressions (Scheme R7RS, Common Lisp & Emacs Lisp)

```blood
// Scheme R7RS (default): nested #| |# comments, #; datum comments, dotted pairs, #u8, #:kw
let src: str = """
#| outer #| nested |# comment |#
(define (point x y)
  (#:tag . (#u8(1 2 3) #; ignored #(x y))))
"""
let expr: sexpr_edn.SExpr = sexpr_edn.parse_sexpr(src)?
let compact: str = sexpr_edn.to_sexpr_string(expr)
let pretty: str = sexpr_edn.to_sexpr_pretty(expr)
assert sexpr_edn.parse_sexpr(pretty)? == expr

// Multi-datum streams
let forms: Vec<sexpr_edn.SExpr> = sexpr_edn.parse_sexpr_all("1 '(a b) #x2A #\\newline")?
assert forms.len() == 4u64

// Common Lisp / Emacs Lisp dialects
let cl: sexpr_edn.SExpr = sexpr_edn.parse_sexpr_with("(t nil :port 8080)", sexpr_edn.SExprOptions.common_lisp())?
let el: sexpr_edn.SExpr = sexpr_edn.parse_sexpr_with("[?a ?\\x1b :ok]", sexpr_edn.SExprOptions.elisp())?
```

### 2. Rivest Canonical S-Expressions (`csexp` — SPKI / GnuPG)

```blood
// Zero-allocation canonical validation (verified under @budget(max_heap_allocs: 0))
sexpr_edn.csexp_validate("(5:snark3:was4:here)")?
assert sexpr_edn.csexp_is_valid("(3:rsa(1:n4:ABCD)(1:e[10:text/plain]3:655))")
assert !sexpr_edn.csexp_is_valid("01:a") // leading zeros forbidden

// Parse, encode canonical binary, and encode/decode {Base64} transport
let expr: sexpr_edn.Csexp = sexpr_edn.csexp_parse("(3:abc[4:mime]2:hi)")?
let raw: Vec<u8> = sexpr_edn.csexp_encode(expr)
let transport: str = sexpr_edn.csexp_encode_transport(expr)
assert sexpr_edn.csexp_decode_transport(transport)? == expr

// Advanced human-readable syntax
let adv: sexpr_edn.Csexp = sexpr_edn.csexp_parse_advanced("(rsa-pkcs1 #616263# [image/gif]\"12345\")")?
```

### 3. Clojure EDN & Bidirectional JSON Bridge

```blood
let doc: sexpr_edn.Edn = sexpr_edn.parse_edn("""
;; Commas are whitespace; chained #_ discards both :old and :stale
#myapp/User {
  :id #uuid "af6d8699-f442-4dfd-8b26-37d80543186b",
  :created #inst "2026-12-30T00:00:00Z",
  :balance 199.95M,
  :seq 9999999999999999999999N,
  :roles #{:admin :dev},
  #_ #_ :old :stale
  :active true
}
""")?

// Compact & pretty printing
assert sexpr_edn.parse_edn(sexpr_edn.to_edn_pretty(doc))? == doc

// Bidirectional JSON bridge (`std.json.Value` / RFC 8259 JSON)
let json_text: str = sexpr_edn.edn_to_json(doc)?
let back_to_edn: sexpr_edn.Edn = sexpr_edn.json_to_edn("{\"hello\":\"world\",\"count\":42}")?
assert back_to_edn.get_kw("hello") == .Some(.String("world"))
```

## API Overview

| Module | Key Types & Functions |
|---|---|
| `error.blood` | `DEFAULT_MAX_DEPTH` (`128`), `Position`, `ErrorKind`, `Error { line, col, byte_offset, kind, message }` |
| `lut.blood` | `SEXPR_LUT`, `EDN_LUT`, `CSEXP_LUT`, `f64_total_eq`, `f64_total_hash`, UTF-8 & formatting helpers |
| `sexpr.blood` | `SExpr`, `SExprOptions` (`.r7rs()`, `.common_lisp()`, `.elisp()`, `.scheme_no_keywords()`), `SExprPrintOptions`, `parse_sexpr`, `parse_sexpr_with`, `parse_sexpr_all`, `parse_sexpr_all_with`, `parse_sexpr_bytes_with`, `to_sexpr_string`, `to_sexpr_string_with`, `to_sexpr_pretty`, `to_sexpr_pretty_with`, `write_sexpr_into` |
| `csexp.blood` | `Csexp`, `csexp_validate`, `csexp_validate_with_depth`, `csexp_validate_all`, `csexp_is_valid`, `csexp_parse`, `csexp_parse_with_depth`, `csexp_parse_all`, `csexp_encode`, `csexp_encode_into`, `csexp_encoded_len`, `csexp_encode_transport`, `csexp_decode_transport`, `csexp_parse_advanced`, `csexp_to_advanced_string` |
| `edn.blood` | `Edn`, `EdnOptions` (`.strict()`, `.lenient_collections()`), `EdnJsonOptions`, `parse_edn`, `parse_edn_with`, `parse_edn_all`, `parse_edn_all_with`, `parse_edn_bytes_with`, `to_edn_string`, `to_edn_pretty`, `to_edn_pretty_with`, `write_edn_into`, `edn_to_json`, `edn_to_json_with`, `edn_to_json_value`, `edn_str_to_json`, `json_to_edn`, `json_to_edn_with`, `json_value_to_edn` |

## Parity & Coverage Matrix

| Feature | Upstream Reference | `sexpr_edn` (`v0.1.0`) | Notes |
|---|---|---|---|
| SExpr atoms, `#t`/`#f`/`#true`/`#false`, `#nil`, `i64`/`u64`/`f64`, chars, strings, bytes | `lexpr-rs` | Full | Includes `+inf.0`/`-inf.0`/`+nan.0`/`-nan.0` & R7RS `#b`/`#o`/`#d`/`#x`/`#e`/`#i` |
| SExpr lists, dotted pairs `(a b . c)`, vectors `#(...)`, bytevectors `#u8(...)` / `#vu8(...)` | `lexpr-rs` | Full | Iterative flat lists + canonical `cons`/`dotted_list` normalization (no stack overflow on long lists) |
| SExpr dialects (R7RS, Common Lisp, Emacs Lisp) | `lexpr-rs` | Full | Configurable keywords (`#:`, `:`, `postfix:`), `nil`/`t`, brackets, Elisp chars `?c` & unibyte strings |
| SExpr nested `#| ... |#` comments & `#;` datum comments | R7RS | Full | Supports arbitrary nesting and chained `#; #;` datum discards |
| SExpr pipe-quoted symbols `\|...\|` & quote shorthands `'`, `` ` ``, `,`, `,@` | R7RS / `lexpr-rs` | Full | Automatic pipe quoting on print for lossless symbol roundtrips |
| SExpr compact & pretty printing | `lexpr-rs` | Full | Direct `std.text.Builder` emission |
| Rivest Canonical S-Expressions (`<len>:<bytes>`, `(...)`, `[hint]`) | `draft-rivest-sexp-00` | Full | Single-allocation `csexp_encode`, strict leading-zero rejection |
| Rivest Transport `{Base64}` & Advanced human-readable syntax | `draft-rivest-sexp-00` | Full | Tokens, quoted escapes, `#hex#`, `\|b64\|`, `{transport}`, `[hint]` |
| Rivest zero-allocation validator `csexp_validate` | — | Full | Iterative O(1)-stack validator proved with `@budget(max_heap_allocs: 0)` |
| EDN primitives, `BigInt` (`N`), `BigDecimal` (`M`), chars (`\newline`, `\uXXXX`), strings (UTF-16 surrogates) | `edn-format/edn` / `edn-rs` | Full | Strict spec compliance (rejects leading zeros, `.5`, invalid escapes) |
| EDN symbols & keywords with namespaces (`ns/name`, `:ns/name`, `/`) | `edn-format/edn` | Full | Rejects `::foo`, `:/`, `/foo`, `foo/`, `a/b/c` |
| EDN collections (`(...)`, `[...]`, `{...}`, `#{...}`) | `edn-format/edn` / `edn-rs` | Full | Rejects odd maps; enforces unique map keys & set elements (configurable via `EdnOptions`) |
| EDN commas as whitespace, `;` comments, chained `#_` discard (`#_ #_ a b c`) | `edn-format/edn` / `edn-rs` | Full | Recursive chained discard with `max_depth` guard |
| EDN tagged elements (`#inst`, `#uuid`, `#ns/Tag`) | `edn-format/edn` / `edn-rs` | Full | Full nested tagged values + `#_`/comment tolerance between tag and value |
| EDN ↔ JSON bridge (`edn_to_json` / `json_to_edn`) | `edn-rs` | Full | Integrates directly with `std.json.Value` |
| 128-bit integer storage (`i128`/`u128`) in SExpr | `lexpr-rs` | Partial | SExpr stores `i64`/`u64` (overflows fail cleanly with `NumberOverflow`); EDN supports arbitrary-precision `BigInt` (`N`) & `BigDecimal` (`M`) |
| Per-node source spans (`Datum<Span>`) & `serde` derive macros | `lexpr-rs` / `edn-rs` | Not in v0.1.0 | `Error` carries exact `line`, `col`, `byte_offset`; AST-level span attachment left for a future release |

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against upstream Rust crate using identical fixtures, identical FNV-1a 64-bit output checksums (`14338014732909194052`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 52-sexpr-edn Benchmark Workload (Scheme R7RS S-Expressions + Clojure EDN Parse & Canonical AST Fold)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.323 ms/call | 0.675 ms/call | **Blood 2.09× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1640 KiB | 2032 KiB | -19% |
| **Native ELF binary** (stripped release) | 282.1 KiB | 484.6 KiB | -42% |
| **Release build time** (cold) | 2.3s | 4.4s | 1.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.566 ms/call | 0.920 ms/call | **Blood 1.63× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 159.0 KiB / **55.7 KiB** | 225.2 KiB / 85.5 KiB | -35% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 95.0 KiB / **47.5 KiB** | 154.5 KiB / 74.9 KiB | -37% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=30 executed=30 passed=30 failed=0 skipped=0 refused=0` (1.04s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.09× faster natively** (`0.323 ms` vs `0.675 ms`) and **Blood is 1.63× faster in WASM32** (-37% `Oz` gz), with `0 unsafe`, `caps: []`, -42% native ELF, and -19% Peak RSS.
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

## License & Credits

Licensed under the Apache License, Version 2.0 ([`LICENSE`](./LICENSE)). See [`NOTICE.md`](./NOTICE.md) for upstream attribution (`rotty/lexpr-rs`, `naomijub/edn-rs`, R7RS, Rivest `draft-rivest-sexp-00`, and `edn-format/edn`).
