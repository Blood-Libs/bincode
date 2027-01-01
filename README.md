# `bincode` — Pure Blood Bincode v2 (`standard`) & v1 (`legacy`) Binary Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/bincode/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/bincode/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/bincode@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/bincode/](https://blood-libs.github.io/bincode/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Core, Math & Systems

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.248 ms | 0.323 ms | **Blood 1.30× faster** |
| WASM32 `Oz` gz | 18.3 KiB | 15.7 KiB | +16% |
| Native ELF / RSS | 224.9 KiB / 1648 KiB | 329.6 KiB / 1872 KiB | -32% ELF |
| LLVM Tests | 33/33 passed (1.51s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Independent, clean-room implementation of the **Bincode 2.0** (and Bincode 1.x legacy) compact binary
serialization format in pure Blood `v0.0.26`.

- **Zero capabilities (`caps: []`)** — pure computation, no host I/O or syscalls.
- **Zero `unsafe`**, **zero FFI**, **zero external dependencies** (only `std`).
- **Freestanding `wasm32-unknown-unknown` compatible**, plus native LLVM and the Blood BIR VM.
- **Engineered for throughput:** single-pass `Encoder` backed by `std.bytes.Bytes`, true
  zero-allocation `SliceEncoder` (`encode_into_slice`) with unaligned word stores and SIMD
  `std.slice.copy_bytes`, `@derive(Copy)` zero-copy `Decoder` (`SliceReader`) with inline 1-byte
  (`<= 250`) varint fast paths at every offset, constant-folded `Config` flags, and verified
  `@budget(max_heap_allocs: 0)` hot paths.

## Installation

```sh
blood pkg add github:Blood-Libs/bincode@v0.1.0
```

## Wire Format Summary

| Type / Concept | `Config.standard()` (Bincode v2) | `Config.legacy()` (Bincode v1) |
|---|---|---|
| Byte order | Little-Endian (configurable via `.with_big_endian()`) | Little-Endian (configurable via `.with_big_endian()`) |
| `bool` | 1 byte: `0x00` (`false`), `0x01` (`true`); `>= 2` rejected | 1 byte: `0x00` / `0x01`; `>= 2` rejected |
| `u8` / `i8` | 1 raw byte | 1 raw byte |
| `u16` / `u32` / `u64` / `u128` | Tag-prefixed varint: `0..=250` (1B), `0xFB`+`u16`, `0xFC`+`u32`, `0xFD`+`u64`, `0xFE`+`u128` | Fixed-width 2 / 4 / 8 / 16 bytes |
| `i16` / `i32` / `i64` / `i128` | ZigZag (`(v << 1) ^ sign_mask`) + varint | Two's-complement fixed-width 2 / 4 / 8 / 16 bytes |
| `f32` / `f64` | IEEE 754 binary32 (4B) / binary64 (8B), bit-exact NaNs & subnormals | IEEE 754 binary32 (4B) / binary64 (8B), bit-exact |
| `char` | Raw 1..=4 UTF-8 bytes (NO length prefix) | Raw 1..=4 UTF-8 bytes (NO length prefix) |
| `str` / `[u8]` / `Vec<T>` | `u64` length (varint) + payload bytes/items | `u64` length (8B fixint) + payload bytes/items |
| Fixed array `[T; N]` | `N` elements directly (NO length prefix) | `N` elements directly (NO length prefix) |
| `Option<T>` | Always 1-byte tag (`0` None / `1` Some + `T`) | Always 1-byte tag (`0` None / `1` Some + `T`) |
| `Result<T, E>` | `u32` varint discriminant (`0` Ok / `1` Err) + payload | `u32` fixint discriminant (4B) + payload |
| `enum` | `u32` varint variant index + variant fields | `u32` fixint variant index (4B) + variant fields |
| `struct` / tuple | Fields concatenated in declaration order, no padding | Fields concatenated in declaration order, no padding |

## Quick Start

### 1. Encode & Decode with `Config.standard()` and `Config.legacy()`

```blood
// Bincode v2 standard (Little Endian + Varint + No Limit)
let cfg: bincode.Config = bincode.Config.standard()
let bytes: Vec<u8> = bincode.encode_to_vec((42u32, -7i64, "hello"), cfg)?
let ((a, b, s), consumed): ((u32, i64, str), u64) =
    bincode.decode_from_slice<(u32, i64, str)>(bytes.view_of(), cfg)?

// Bincode v1 legacy (Little Endian + Fixint + No Limit)
let legacy: bincode.Config = bincode.Config.legacy()
let v1_bytes: Vec<u8> = bincode.encode_to_vec("Hello 🌍", legacy)?
let text: str = bincode.decode_from_slice_exact<str>(v1_bytes.view_of(), legacy)?

// Big-endian + byte budget limit (DoS / OOM protection)
let safe: bincode.Config = bincode.Config.standard()
    .with_big_endian()
    .with_limit(65_536u64)
let (items, _): (Vec<u32>, u64) = bincode.decode_from_slice<Vec<u32>>(untrusted, safe)?
```

### 2. Zero-Allocation `SliceEncoder` & Zero-Copy `Decoder`

```blood
let buf: [u8; 256] = [0u8; 256]
let written: u64 = bincode.encode_into_slice_with(mut buf, bincode.Config.standard()) { mut se, mut dst =>
    se.write_u64(mut dst, 1_700_000_000u64)?
    se.write_i32(mut dst, -42i32)?
    se.write_char(mut dst, 0x1F980u32)? // '🦀' (4 raw UTF-8 bytes)
    se.write_str(mut dst, "zero-alloc")?
}

let d: bincode.Decoder = bincode.Decoder.standard(buf[0u64..written])
let ts: u64 = d.read_u64()?
let delta: i32 = d.read_i32()?
let glyph: u32 = d.read_char()?
let label_utf8: [u8] = d.read_str_bytes()? // zero-copy validated UTF-8 view (0 heap allocs)
d.finish()?
```

### 3. Custom Structs & Enums (`Encode`, `EncodeSlice`, `Decode`)

```blood
pub struct Point {
    pub x: i32
    pub y: i32
    pub label: str
}

impl bincode.Encode for Point {
    fn encode(v: Self, mut enc: bincode.Encoder) fails { bincode.BincodeError } {
        enc.write_i32(v.x)
        enc.write_i32(v.y)
        enc.write_str(v.label)
    }
}

impl bincode.Decode for Point {
    fn decode(de: bincode.Decoder) -> (Self, bincode.DecodeState) fails { bincode.BincodeError } {
        let d: bincode.Decoder = de
        let x: i32 = d.read_i32()?
        let y: i32 = d.read_i32()?
        let label: str = d.read_str()?
        (Point { x, y, label: move label }, d.state())
    }
}
```

### 4. Dynamic `BincodeSchema` & `BincodeValue`

```blood
let schema: bincode.BincodeSchema = .Struct([
    bincode.SchemaField.new("id", .U64),
    bincode.SchemaField.new("tags", bincode.BincodeSchema.seq(.Str)),
])
let val: bincode.BincodeValue = .Struct([
    .U64(1024u64),
    .Seq([.Str("v2"), .Str("blood")]),
])
let wire: Vec<u8> = bincode.encode_value(schema, val, bincode.Config.standard())?
let decoded: bincode.BincodeValue = bincode.decode_value_exact(schema, wire.view_of(), bincode.Config.standard())?
```

## Architecture & Module Map

| File | Responsibility |
|---|---|
| `error.blood` | `BincodeError` and `IntegerType` (`Copy`, `Eq`, `Show`) matching `bincode` 2.0 error taxonomy |
| `config.blood` | `Endian`, `IntEncoding`, `Config` presets (`standard()`, `legacy()`), fluent builders, packed flags |
| `int128.blood` | 16-byte `Copy` `U128` and two's-complement `I128` with ordering, LE/BE conversions, and decimal `Show` |
| `varint.blood` | Official Bincode v2 tag-prefixed varint (`0..=250`, `0xFB..0xFE`), branchless ZigZag, `Bytes` & `[u8]` codecs |
| `encoder.blood` | Single-pass `Encoder` (`std.bytes.Bytes`), zero-alloc `SliceEncoder`, and `SizeWriter` |
| `decoder.blood` | `@derive(Copy)` zero-copy `Decoder` (`SliceReader`), byte-limit accounting, raw UTF-8 `char`, bulk typed readers |
| `codec.blood` | `Encode`, `EncodeSlice`, `Decode` traits + std impls + top-level `encode_to_vec`, `encode_into_slice`, `decode_from_slice` |
| `value.blood` | `BincodeSchema` and lossless `BincodeValue` dynamic codec with `max_depth` protection |

## Parity vs Upstream (`bincode-org/bincode` `2.0.1`)

Studied release: `bincode` `2.0.1` (commit `4673360aa638b2b907dff24538de54f258d157da`, MIT).

| Upstream Feature / Module | Status | Notes |
|---|---|---|
| `config::{standard, legacy}` (LE/BE, Varint/Fixint, Limit) | **Full Parity** | Packed flag representation constant-folds away in release builds |
| `varint` (`0..=250`, `251..254`, ZigZag, non-canonical accept, `0xFF` reserved reject) | **Full Parity** | Includes exact signed/unsigned `IntegerType` error mapping |
| Primitives (`bool`, `u8..u128`, `i8..i128`, `f32`/`f64`, `char` raw UTF-8, `str`, `[u8]`, `Duration`, `NonZero*`) | **Full Parity** | Bit-exact IEEE 754 NaN/subnormals; `Duration` overflow/normalization |
| Containers (`Option`, `Result`, `Vec`, `Map`, tuples, fixed arrays, enums) | **Full Parity** | 1-byte `Option` even in `legacy()`, `u32` enum/`Result` discriminants |
| `encode_to_vec`, `encode_into_slice`, `decode_from_slice`, `SizeWriter` | **Full Parity+** | Single-pass `encode_to_vec`, true 0-alloc `SliceEncoder`, reusable `Encoder.clear()` |
| Byte limits (`Config.with_limit` / container anti-OOM claim/unclaim) | **Full Parity** | Prevents OOM on malicious length prefixes (`u64::MAX`) |
| Dynamic `BincodeSchema` + `BincodeValue` | **Extension** | Lossless dynamic schema codec with `MaxDepthExceeded` protection |
| `bincode_derive` proc-macro / `std::io::{Read, Write}` | Not applicable | Blood uses explicit trait impls, closures, or `BincodeSchema`; core is `caps: []` |

## Testing & Verification

```sh
blood check
blood lint
blood test --engine vm
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `bincode` 2 using identical fixtures, identical FNV-1a 64-bit output checksums (`804602503776422419`), ABBA interleaving, and `5×` liveness gates. Full harness and all 108 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 101-bincode Benchmark Workload (Bincode v2 `standard()` + v1 `legacy()` Roundtrip)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.248 ms/call | 0.323 ms/call | **Blood 1.30× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1648 KiB | 1872 KiB | -12% |
| **Native ELF binary** (stripped release) | 224.9 KiB | 329.6 KiB | -32% |
| **Release build time** (cold) | 3.6s | 3.8s | 1.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.529 ms/call | 0.556 ms/call | **Blood 1.05× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 144.7 KiB / **35.3 KiB** | 47.7 KiB / 18.0 KiB | +96% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 45.1 KiB / **18.3 KiB** | 45.1 KiB / 15.7 KiB | +16% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=33 executed=33 passed=33 failed=0 skipped=0 refused=0` (1.51s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.30× faster natively** (`0.248 ms` vs `0.323 ms`) and **Blood is 1.05× faster in WASM32** (+16% `Oz` gz), with `0 unsafe`, `caps: []`, -32% native ELF, and -12% Peak RSS.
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

## License & Attribution

Licensed under the **MIT License** ([LICENSE](LICENSE)).
See [NOTICE.md](NOTICE.md) for attribution to `bincode-org/bincode` (`v2.0.1`, Ty Overby, Zoey Riordan, Victor Koenders, and contributors).
