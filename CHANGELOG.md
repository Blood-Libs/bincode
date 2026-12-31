# Changelog

All notable changes to `bincode` are documented in this file.

## [0.1.0] - 2026-12-31

### Added
- Pure Blood `v0.0.26` implementation (`caps: []`, zero `unsafe`, zero external dependencies,
  freestanding `wasm32-unknown-unknown` compatible) of the Bincode v2 (`standard`) and v1
  (`legacy`) binary wire format.
- **Configuration (`config.blood`):** `Endian` (`Little`, `Big`), `IntEncoding` (`Varint`,
  `Fixint`), optional byte `limit`, presets `Config.standard()` and `Config.legacy()`, and
  fluent builders (`with_little_endian`, `with_big_endian`, `with_variable_int_encoding`,
  `with_fixed_int_encoding`, `with_limit`, `with_no_limit`).
- **128-bit integers (`int128.blood`):** 16-byte `Copy` `U128` and two's-complement `I128`
  with ordering, LE/BE conversions, bit ops, wrapping arithmetic, and base-10 `Show`.
- **Bincode v2 Varint & ZigZag (`varint.blood`):** exact tag-prefixed varint codec
  (`0..=250`, `0xFB`+`u16`, `0xFC`+`u32`, `0xFD`+`u64`, `0xFE`+`u128`) in LE/BE, branchless
  ZigZag (`i16`/`i32`/`i64`/`i128`), O(1) `varint_len_*`, direct `Bytes` pushers using
  `push_u24_{le,be}` and unaligned word stores, direct `[u8]` slice writers, and strict tag
  validation with signed/unsigned `IntegerType` diagnostics.
- **Encoders (`encoder.blood`):** single-pass `Encoder` backed by reusable `std.bytes.Bytes`,
  true zero-allocation `SliceEncoder` writing directly into `mut [u8]` with unaligned word
  stores and SIMD `copy_bytes`, and zero-allocation `SizeWriter`.
- **Zero-copy `Decoder` (`decoder.blood`):** `@derive(Copy)` `SliceReader` cursor over `[u8]`
  with inline 1-byte varint fast paths, unaligned `load_u{16,32,64}_{le,be}`, raw 1..4-byte
  UTF-8 `char` decoding, bit-exact IEEE 754 `f32`/`f64`, strict `bool`/`Option`/`Result`/enum
  validation, and anti-OOM byte-limit accounting (`claim_bytes` / `claim_container` /
  `unclaim_bytes`).
- **Typed traits & helpers (`codec.blood`):** `Encode`, `EncodeSlice`, and `Decode` traits
  with standard implementations (`()`, `bool`, integers, `U128`/`I128`, `f32`/`f64`, `str`,
  `Option<T>`, `Result<T, E>`, `Vec<T>`, `Map<K, V>`, tuples, `BincodeDuration`), plus
  `encode_to_vec`, `encode_into_slice`, `encode_to_slice`, `measure_size`, `decode_from_slice`,
  and `decode_from_slice_exact`.
- **Dynamic schema codec (`value.blood`):** `BincodeSchema` and lossless `BincodeValue`
  supporting all Bincode types with nesting depth limits and zero-trap decoding on arbitrary
  untrusted byte streams.
- **Comprehensive verification suite:** exact upstream wire vectors across all 4 config
  combinations, `@budget(max_heap_allocs: 0)` zero-allocation proofs, DoS limit tests, and
  `std.Tape` property/fuzz suites.
