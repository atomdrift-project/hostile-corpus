# Compiled AppleScript

`stage4.scpt.zst` is a real obfuscated AppleScript stealer stage, stored
zstd-compressed. Never run it. No license (see `../README.md`).

- SHA-256 (uncompressed): `90afbc8e8c3f9ad84d663cb6ba17f60cc97cad23d39f2548bc3dfa752ed9a9c5`
- Origin: in-the-wild specimen, identified by the SHA-256 above.
- Tests: `src/formats/scpt/tests.rs` and `src/formats/scpt/parser/tests.rs`
  check the recovered commands and targeted files.
