# Third-Party Notices and Attribution

This package (`ion`) is an independent, clean-room implementation of the **Amazon Ion 1.0**
data model, **Ion 1.0 Text** reader/writer, **Ion 1.0 Binary** reader/writer, **System & Local
Symbol Tables**, and **Ion-to-JSON Downconverter** written in pure Blood `v0.0.26` (`caps: []`,
zero `unsafe`, zero I/O, zero external dependencies, compatible with native LLVM targets, the Blood
BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

### `amazon-ion/ion-rust`
- **Repository:** <https://github.com/amazon-ion/ion-rust>
- **Commit studied:** `2d1b091ec879735da0a11a9f14c1e65d7ffcc364`
- **Original License:** Apache-2.0
- **Original Notice (`NOTICE`):**
  - `ion-rust`
  - `Copyright 2021 Amazon.com, Inc. or its affiliates. All Rights Reserved.`

Data model semantics (`IonType`, `Element`, `Value`, `Decimal`, `Timestamp`, `SymbolTable`,
`IonEq`/`IonDataOrd`), text quoting/escaping rules, binary encoding wire-format details, and
conformance test cases were studied from `amazon-ion/ion-rust` and re-implemented idiomatically in
pure Blood.

## Specifications Implemented Clean-Room

- **Amazon Ion 1.0 Specification** (<https://amazon-ion.github.io/ion-docs/docs/spec.html>) — all
  13 Ion types, all 13 typed nulls, arbitrary annotations, comments, long strings, Base64 blobs,
  short/long clobs, S-expression operator symbols, and strict Ion structural equivalence (`ion_eq`).
- **Amazon Ion 1.0 Binary Encoding** (<https://amazon-ion.github.io/ion-docs/docs/binary.html>) —
  IVM (`0xE0 0x01 0x00 0xEA`), NOP padding, type descriptors (`0x0..0xE`), `VarUInt`, `VarInt`,
  `UInt`/`Int`, IEEE-754 0B/4B/8B floats, exact signed-magnitude decimals, UTC-encoded variable-precision
  timestamps, sorted structs (`0xD1`), and annotation wrappers.
- **Amazon Ion 1.0 Symbol Tables** (<https://amazon-ion.github.io/ion-docs/docs/symbols.html>) —
  System Symbol Table v1.0 (`$1..=$9`), Local Symbol Tables (`$ion_symbol_table`), append mode
  (`imports: $ion_symbol_table`), placeholder slots, and IVM resets.
- **Amazon Ion JSON Downconversion Guide**
  (<https://amazon-ion.github.io/ion-docs/docs/guides/json-downconversion.html>) — RFC 8259 JSON
  downconversion for all 13 Ion types.
