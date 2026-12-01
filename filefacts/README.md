# filefacts specimens

Real malware read by filefacts' tests, grouped by file format. A test names a
specimen by its path in this directory (`cfml/datasource_shell.cfm.zst`) and
reads it from `$HOSTILE_CORPUS/filefacts/`; see filefacts' `testdata/README.md`
for the fixture policy. Test names and source paths in these notes refer to
the filefacts repository.

**Every file here is live malware or carries it.** Most are stored
zstd-compressed (`<original name>.zst`) and the tests decompress them in
memory; `chm/directory-at-end.chm` is stored as is. Never run, open or boot
one.

## License

Malware specimens are third-party works with no license. They are not
covered by filefacts' license and are redistributed unmodified, solely as
inert input for static-analysis tests.

## Index

Each directory's note records every specimen's SHA-256, origin and what the
tests assert.

| Directory | Contents | Note |
|---|---|---|
| `cfml/` | ColdFusion webshells | [README](cfml/README.md) |
| `chm/` | Malicious Compiled HTML Help files | [README](chm/README.md) |
| `dos-boot/` | A FAT boot-sector virus | [README](dos-boot/README.md) |
| `dos-com/` | Two DOS COM viruses | [README](dos-com/README.md) |
| `macho/` | A universal Mach-O LCG-XOR launcher; a dylib with Darwin `$`-variant imports | [lcg_xor_executable_constants](macho/lcg_xor_executable_constants.md), [macho-darwin-variant-symbols](macho/macho-darwin-variant-symbols.md) |
| `php/` | A PHP webshell saved as `.txt` | [README](php/README.md) |
| `rtf/` | An RTF with a malformed header and two OLE objects | [README](rtf/README.md) |
| `scpt/` | An obfuscated AppleScript stealer stage | [README](scpt/README.md) |
| `shell/` | An obfuscated Bash 5.3 script | [README](shell/README.md) |
| `vbs/` | A JavaScript-in-VBS wrapper | [README](vbs/README.md) |
