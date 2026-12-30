# `ion` — Pure Blood Amazon Ion 1.0 Text & Binary Codec

Pure Blood `v0.0.26` implementation of the **Amazon Ion 1.0** data format: full 13-type data model
with arbitrary annotations, **Ion 1.0 Text** reader & compact/pretty writer, **Ion 1.0 Binary**
reader & writer, **System & Local Symbol Tables** with O(1) HashDoS-resistant interning
(`std.SecureMap`), format transcoder, and **RFC 8259 JSON** downconverter.

- **`caps: []`** — zero ambient capabilities, zero I/O, zero FFI
- **`0 unsafe`** — 100% memory-safe pure Blood
- **`0` external dependencies** — only Blood `std`
- **Portable** — compatible with native LLVM, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`

## Installation

```sh
blood pkg add github:Blood-Libs/ion@v0.1.0
```

## Quick Start

```blood
// Auto-detect Ion 1.0 Binary (IVM 0xE0 0x01 0x00 0xEA) or UTF-8 Text
let elems: Vec<ion.Element> = ion.read_text(r#"
    event::v1::{
        id: 42,
        amount: 19.99,
        created_at: 2024-01-15T10:30:00.123-03:00,
        tags: [billing, 'high priority'],
        payload: {{aGVsbG8=}},
        expr: (+ 1 2)
    }
"#)?

// Transcode lossless Ion 1.0 Text -> Binary -> Pretty Text
let bin: Vec<u8> = ion.write_binary(elems.view_of())?
assert ion.is_binary(bin.view_of())

let decoded: Vec<ion.Element> = ion.read_all(bin.view_of())?
assert ion.ion_eq_stream(elems.view_of(), decoded.view_of())

let pretty: str = ion.binary_to_text_pretty(bin.view_of())?
let json_str: str = ion.to_json(decoded.view_of())
```

## API Overview

| Category | Public API |
|---|---|
| **Auto-Detect & Transcode** | `read_all`, `read_all_with`, `read_one`, `read_one_text`, `is_binary`, `text_to_binary`, `binary_to_text`, `binary_to_text_pretty` |
| **Text Codec** | `read_text`, `read_text_with`, `write_text`, `write_text_pretty`, `write_text_with`, `Element.to_text`, `Element.to_text_pretty` |
| **Binary Codec** | `read_binary`, `read_binary_with`, `write_binary`, `write_binary_with`, `ION_1_0_IVM`, `write_var_uint`, `write_var_int` |
| **JSON Downconversion** | `to_json`, `to_json_pretty`, `to_json_element` |
| **Data Model** | `IonType`, `Value`, `Element`, `IonInt`, `Decimal`, `Timestamp`, `TimestampPrecision`, `TimestampOffset` |
| **Equality & Ordering** | `Element.ion_eq`, `Value.ion_eq`, `ion_eq_stream`, `Element.ion_cmp`, `Value.ion_cmp`, `Decimal.ion_eq`, `Decimal.numeric_eq`, `Decimal.numeric_cmp`, `Timestamp.ion_eq`, `Timestamp.instant_eq`, `Timestamp.instant_cmp` |
| **Symbol Tables** | `SymbolId`, `SymbolTable`, `system_text_for`, `system_sid_for`, `SID_*` constants |
| **Errors & Anti-DoS** | `Error`, `ErrorKind`, `ReadOptions` (`max_depth = 128`, `max_allocation_bytes = 64 MiB`), `WriteOptions` |

## Parity & Coverage vs `amazon-ion/ion-rust`

| Feature | Status | Notes |
|---|---|---|
| All 13 Ion 1.0 types + all 13 typed nulls | **Full** | `Null(IonType)`, `Bool`, `Int`, `Float`, `Decimal`, `Timestamp`, `String`, `Symbol`, `Blob`, `Clob`, `Struct`, `List`, `SExp` |
| Arbitrary-precision integers (`IonInt`) | **Full** | Inline `Small(i64)` fast path + `Big(std.bigint.BigInt)` |
| Exact `Decimal` (precision, scale, `-0d0`) | **Full** | Arbitrary-precision coefficient + `i64` exponent + distinct negative zero |
| Variable-precision `Timestamp` | **Full** | `Year`, `Month`, `Day`, `Minute`, `Second`, unlimited fractional digits, UTC/local/`-00:00` offsets |
| Strict Ion Equivalence (`ion_eq`) & Ordering (`ion_cmp`) | **Full** | Typed nulls, `NaN == NaN`, `-0e0 != 0e0`, `0d0 != 0.0 != -0d0`, multiset `Struct` |
| Ion 1.0 Text Reader | **Full** | Comments `//` & `/* */`, UTF-8 BOM, dec/hex/bin ints with `_`, concatenated `'''` strings, `\x`/`\u` surrogate pairs/`\U`/`\NL`, blobs, short/long clobs, S-exp operators, trailing commas |
| Ion 1.0 Text Writer (compact + pretty) | **Full** | Direct `std.text.Builder` output, smart unquoted symbol detection |
| Ion 1.0 Binary Reader | **Full** | IVM, NOP pads (top-level/sequence/struct), `0x0..0xE`, `L=14`/`L=15`, sorted structs `0xD1`, 0B/4B/8B floats, annotation wrappers |
| Ion 1.0 Binary Writer | **Full** | Automatic IVM + minimal `$ion_symbol_table` local symbol table emission with O(1) `std.SecureMap` interning |
| System & Local Symbol Tables (`$1..=$9`, append, reset) | **Full** | Replace, `imports: $ion_symbol_table` append, null/non-string placeholder slots, IVM resets |
| Ion -> JSON Downconversion | **Full** | RFC 8259 compliant downconversion across all 13 Ion types |
| Anti-DoS Limits (`max_depth`, `max_allocation_bytes`) | **Full** | Enforced in both text and binary readers |
| Unknown-text symbols (`$0` / null LST slot dereference) | **Partial** | Null/non-string LST entries reserve SID slots per spec; dereferencing an unknown-text SID (`$0` or null slot) returns `ErrorKind.UnknownSymbolId` because `Element` represents symbol text as `str` |
| Shared Symbol Table Catalogs / Ion 1.1 / Ion Hash / Serde | **Phase 2** | Shared table imports with `max_id` reserve placeholder SIDs; external catalog lookup, experimental Ion 1.1 macros, and Ion Hash are deferred |

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

## License & Credits

Licensed under the **Apache License, Version 2.0** (`LICENSE`).
Independent pure Blood port studying [`amazon-ion/ion-rust`](https://github.com/amazon-ion/ion-rust)
(commit `2d1b091ec879735da0a11a9f14c1e65d7ffcc364`, Copyright 2021 Amazon.com, Inc. or its
affiliates). See [`NOTICE.md`](NOTICE.md) for full attribution.
