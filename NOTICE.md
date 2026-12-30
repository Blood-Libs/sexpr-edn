# Notice and Attribution

`Blood-Libs/sexpr-edn` (`sexpr_edn`) is an independent pure-Blood implementation of **S-Expressions (Scheme R7RS / Common Lisp / Emacs Lisp)**, **Rivest Canonical S-Expressions (`csexp`)**, and **Clojure EDN (`edn-format/edn`)**, inspired by and validated against the grammar, semantics, and test suites of the following upstream open-source projects and public specifications:

## 1. `rotty/lexpr-rs`

- **Upstream repository:** `https://github.com/rotty/lexpr-rs`
- **Version studied:** `lexpr 0.3.0`
- **Exact commit SHA:** `61b93c08ee428828f7fe03f71aed2a72942dfae1`
- **Upstream license:** Dual-licensed under `Apache-2.0 OR MIT`
- **Upstream authors:**
  ```text
  Andreas Rottmann <mail@r0tty.org>
  ```

## 2. `naomijub/edn-rs` (`edn-rs/edn-rs`)

- **Upstream repository:** `https://github.com/naomijub/edn-rs`
- **Version studied:** `edn-rs 0.19.0`
- **Exact commit SHA:** `557ac2732fb2499bd0d037b02aa5f9f96eff2faf`
- **Upstream license:** `MIT`
- **Upstream authors:**
  ```text
  Julia Naomi <jnboeira@outlook.com>
  Eva Pace <eba.pachi@gmail.com>
  Kevin Nakamura <grinkers@grinkers.net>
  ```

## 3. Specifications Referenced

- **R7RS-small** (Revised7 Report on the Algorithmic Language Scheme) — datum syntax, `#| ... |#` nested comments, `#;` datum comments, `#u8(...)` bytevectors, pipe-quoted symbols.
- **Ronald L. Rivest — S-Expressions** (`draft-rivest-sexp-00`, SPKI / GnuPG) — canonical binary representation, display hints, `{Base64}` transport format, and advanced human-readable format.
- **EDN Specification** (`https://github.com/edn-format/edn`) — Extensible Data Notation.

All `.blood` source code in this repository was written from scratch in pure Blood (`v0.0.26`) with `caps: []`, `deps: []`, and zero `unsafe`, and is distributed under the Apache License, Version 2.0 (see [`LICENSE`](./LICENSE)).
