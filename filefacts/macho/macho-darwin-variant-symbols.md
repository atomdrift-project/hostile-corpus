# Mach-O with Darwin `$`-variant imports

`macho-darwin-variant-symbols.dylib.zst` is real, already-public Mach-O
malware (an x86-64 dylib), stored zstd-compressed. Its `LC_SYMTAB` records
libc calls under Darwin's `$`-variant names. Never load it. No license (see
`../README.md`).

- SHA-256 (uncompressed): `87c5d0c93b80acf61d24e7aaf0faae231ab507ca45483ad3d441b5d1acebc43c`
- Origin: in-the-wild specimen, identified by the SHA-256 above. stng holds
  the same file as `stng/macho/libffmpeg_3cx_x64_xor`.
- Test: `open_normalizes_darwin_variant_import_names` in
  `src/formats/macho/tests.rs`.
