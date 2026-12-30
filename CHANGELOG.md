# Changelog

All notable changes to `ion` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- Complete **Amazon Ion 1.0 Data Model** (`value.blood`, `decimal.blood`, `timestamp.blood`)
  supporting all 13 Ion types, all 13 typed nulls (`null`..`null.sexp`), arbitrary ordered
  annotations (`Element { annotations, value }`), canonical inline `i64` / `std.bigint.BigInt`
  integers (`IonInt`), exact arbitrary-precision `Decimal` preserving scale and `-0d0`, and
  variable-precision `Timestamp` (`Year`, `Month`, `Day`, `Minute`, `Second`) with unlimited
  fractional second precision and UTC/local/unknown offsets.
- Strict Ion 1.0 structural equivalence (`ion_eq`, `ion_eq_stream`) and canonical total ordering
  (`ion_cmp`) handling typed nulls, `NaN == NaN`, `-0e0 != 0e0`, `0d0 != 0.0 != -0d0`, timestamp
  precision/offset sensitivity, and unordered multiset equality for `Struct` (with O(N log N)
  sorted index path for large structs).
- **Ion 1.0 System & Local Symbol Tables** (`symtab.blood`) with exact System Symbol Table v1.0
  (`$1..=$9`), automatic LST extraction/replacement, `imports: $ion_symbol_table` append,
  placeholder SID slots, shared import placeholder reservation, IVM resets, and O(1)
  HashDoS-resistant interning via `std.SecureMap`.
- **Ion 1.0 Text Reader & Writer** (`text_reader.blood`, `text_writer.blood`): `//` and `/* ... */`
  comments, UTF-8 BOM, short & concatenated `'''...'''` long strings, full escape support
  (`\0 \a \b \t \n \v \f \r \? \/ \\ \" \' \NL \xNN \uXXXX` + UTF-16 surrogate pairs + `\UXXXXXXXX`),
  decimal/hex/binary integers with `_`, exact decimals & floats, W3C/ISO-8601 timestamps, Base64
  blobs, short/long clobs, structs with duplicate fields & trailing commas, lists, S-expressions
  with operator symbols, compact & pretty formatting directly into `std.text.Builder`, and
  RFC 8259 JSON downconversion (`to_json`, `to_json_pretty`, `to_json_element`).
- **Ion 1.0 Binary Reader & Writer** (`binary_reader.blood`, `binary_writer.blood`): IVM
  (`0xE0 0x01 0x00 0xEA`), NOP pads, type descriptors `0x0..0xE`, `VarUInt`/`VarInt`, signed/unsigned
  BE integers, 0B/4B/8B IEEE-754 floats, exact decimals, UTC-localized timestamps, sorted structs
  (`0xD1`), annotation wrappers, automatic minimal IVM + `$ion_symbol_table` header emission, and
  configurable anti-DoS `max_depth` (default `128`) and `max_allocation_bytes` (default `64 MiB`).
- **Unified Auto-Detecting API & Transcoder** (`lib.blood`): `read_all`, `read_one`, `read_text`,
  `read_binary`, `write_text`, `write_text_pretty`, `write_binary`, `text_to_binary`,
  `binary_to_text`, `binary_to_text_pretty`, and `to_json`.
- Comprehensive test suite (`model_and_text_tests.blood`, `binary_and_roundtrip_tests.blood`,
  `property_tests.blood`) covering all 13 types, wire-format vectors, equivs/non-equivs,
  lossless Text <-> Binary roundtrips, malformed inputs, anti-DoS limits, and `std.Tape` fuzzing.
