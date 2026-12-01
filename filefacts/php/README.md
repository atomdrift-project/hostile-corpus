# PHP webshell

`php-backdoor.txt.zst` is the public "Php Backdoor v 1.0" webshell saved as
`.txt`, stored zstd-compressed. Never serve or run it. No license (see
`../README.md`).

- SHA-256 (as stored, compressed): `ded7bdb14f9cf7a9af99be04a6ca97273b4443af48e7d5af910268eb660d0ff5`
- Origin: real specimen; source collection to be documented.
- Test: `txt_php_webshell_overrides_text_extension` in
  `src/fileid/tests/languages.rs` checks that a saved webshell that also embeds
  `document.write` is identified as PHP, not text or JavaScript.
