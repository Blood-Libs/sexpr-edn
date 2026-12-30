# Changelog

All notable changes to `Blood-Libs/sexpr-edn` (`sexpr_edn`) are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- Pure Blood (`v0.0.26`) `sexpr_edn` package (`caps: []`, `deps: []`, `0 unsafe`), compatible with native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Shared Diagnostics & LUT Layer (`error.blood`, `lut.blood`):**
  - Structured `Error { line, col, byte_offset, kind, message }` with zero-alloc `Position.from_offset` and `Error.at_byte`.
  - 256-byte O(1) ASCII classification LUTs (`SEXPR_LUT`, `EDN_LUT`, `CSEXP_LUT`), total-order NaN-safe `f64_total_eq` / `f64_total_hash`, UTF-8 scalar decoder, and direct `std.text.Builder` helpers.
- **S-Expressions Module (`sexpr.blood`):**
  - Complete `SExpr` AST (`Nil`, `Null`, `Bool`, `Int`, `UInt`, `Float`, `Char`, `String`, `Symbol`, `Keyword`, `Bytes`, `List`, `DottedList`, `Vector`) with canonical `cons` / `dotted_list` normalization and `car`/`cdr` accessors.
  - Configurable dialects via `SExprOptions` and `SExprPrintOptions`: Scheme R7RS (default), Common Lisp, Emacs Lisp, and minimal Scheme.
  - Full R7RS syntax: `#t`/`#f`/`#true`/`#false`, `#nil`, `#:kw`, `#u8(...)` / `#vu8(...)`, `#(...)`, `#\a`/`#\newline`/`#\xXXXX`, `#b`/`#o`/`#d`/`#x`/`#e`/`#i` numeric prefixes, `+inf.0`/`-inf.0`/`+nan.0`/`-nan.0`, `;` line comments, arbitrarily nested `#| ... |#` block comments, chained `#;` datum comments, pipe-quoted symbols `|...|`, and quote shorthands `'`, `` ` ``, `,`, `,@`.
  - Emacs Lisp extensions: `[...]` vectors, `?c` / `?\uXXXX` / `?\UXXXXXXXX` / `?\N{U+...}` / octal chars, unibyte byte-string escapes, and leading-digit symbols.
  - Multi-datum parsing (`parse_sexpr`, `parse_sexpr_with`, `parse_sexpr_all`, `parse_sexpr_all_with`) with `max_depth = 128` guard and compact + pretty printers writing directly into `std.text.Builder`.
- **Rivest Canonical S-Expressions Module (`csexp.blood`):**
  - Full Ronald Rivest / SPKI / GnuPG specification support: canonical binary `<len>:<bytes>`, `(elem1elem2...)`, and display hints `[hint]<len>:<bytes>`.
  - Single-allocation `csexp_encode` (using exact pre-computed `csexp_encoded_len`), `csexp_parse`, `csexp_parse_all`, `{Base64}` transport (`csexp_encode_transport` / `csexp_decode_transport`), and advanced human-readable format (`csexp_parse_advanced` / `csexp_to_advanced_string`).
  - Iterative O(1)-stack, zero-allocation validator (`csexp_validate`, `csexp_validate_with_depth`, `csexp_validate_all`, `csexp_is_valid`) verified under `@budget(max_heap_allocs: 0)`.
- **Clojure EDN Module (`edn.blood`):**
  - 100% `edn-format/edn` specification compliance: `Nil`, `Bool`, `Int`, `BigInt` (`N`), `Float`, `BigDecimal` (`M`), `Char` (`\a`, `\newline`, `\return`, `\space`, `\tab`, `\uXXXX`), `String` (including UTF-16 surrogate pairs), namespaced `Symbol` & `Keyword` (`foo`, `ns/foo`, `/`, `:foo`, `:ns/foo`), `List`, `Vector`, `Map` (odd-element and duplicate-key validation with hash-bucket promotion for large maps), `Set` (uniqueness validation), and `Tagged` (`#inst`, `#uuid`, `#myapp/Tag`).
  - Commas `,` treated as whitespace, `;` comments, and recursive/chained `#_` discard (`#_ #_ a b c`).
  - Multi-datum `parse_edn_all`, compact (`to_edn_string`) and pretty (`to_edn_pretty`) printers in `std.text.Builder`, and bidirectional JSON bridge (`edn_to_json`, `edn_to_json_value`, `edn_str_to_json`, `json_to_edn`, `json_value_to_edn`).
- **Tests (`sexpr_tests.blood`, `csexp_tests.blood`, `edn_tests.blood`, `property_tests.blood`):**
  - 30 test functions covering key cases ported from `rotty/lexpr-rs` and `naomijub/edn-rs`, Rivest `csexp` canonical/transport/advanced vectors, `@budget(max_heap_allocs: 0)` zero-alloc proof, and `std.Tape` property-based roundtrip + arbitrary-bytes differential fuzzing across all three formats.
