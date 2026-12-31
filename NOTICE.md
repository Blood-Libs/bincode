# Third-Party Notices and Attribution

This package (`bincode`) is an independent, clean-room implementation of the **Bincode v2
(`standard`) and v1 (`legacy`) binary serialization wire format** written in pure Blood
`v0.0.26` (`caps: []`, zero `unsafe`, zero I/O, zero external dependencies, compatible with
native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

### `bincode-org/bincode` (`v2.0.1`)
- **Crate / Repository:** <https://crates.io/crates/bincode/2.0.1> / <https://github.com/bincode-org/bincode>
- **VCS commit studied:** `4673360aa638b2b907dff24538de54f258d157da` (crate release `2.0.1`)
- **Original License:** MIT License
- **Original Authors / Copyright:**
  - Copyright (c) 2014 Ty Overby
  - Zoey Riordan
  - Victor Koenders
  - `bincode` contributors

Wire-format rules, Bincode v2 tag-prefixed varint encoding (`0..=250`, `251` + `u16`, `252` +
`u32`, `253` + `u64`, `254` + `u128`), ZigZag signed encoding, `Fixint` legacy encoding (`u64`
lengths, `u32` enum discriminants, 1-byte `Option` tag), raw UTF-8 `char` encoding, IEEE 754
bit-exact `f32`/`f64`, byte-limit accounting (`LimitExceeded`), `Duration` normalization and
overflow checks, error taxonomy, and conformance test vectors were studied from `bincode`
`2.0.1` and re-implemented idiomatically in pure Blood.
