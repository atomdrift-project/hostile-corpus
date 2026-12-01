# binform fixtures

Malware fixtures for binform's function-recovery tests (`src/tests/fixtures.rs`
and friends). binform looks a fixture up by name in its own `testdata/` first,
then here, so this directory is laid out exactly like binform's `testdata/`:
flat, one set of files per fixture. Moving a fixture between the two needs
no code change. See binform's `testdata/README.md` for the formats and for
blessing goldens (`BINFORM_BLESS=1` rewrites a golden here, beside its
fixture).

For each fixture `NAME`:

- `NAME.zst`: the binary, zstd-compressed. Never decompress one to run it.
- `NAME.md`: source, SHA-256 (uncompressed), size and license, the idioms it
  exercises, and what its test claims.
- `NAME.golden`: binform's expected output, compared by the tests.
- `NAME.rizin.json.zst`: rizin 0.8.2's frozen function listing, the
  independent oracle the tests compare against.

| Fixture | What it is |
|---|---|
| `bot-arc-static`, `bot-arcv2-dynamic` | IoT botnet ELFs for ARC and ARCv2 |
| `bot-csky-static`, `bot-m68k-static`, `bot-mcore-static` | IoT botnet ELFs for C-SKY, m68k and M·CORE |
| `bot-microblaze-pic`, `bot-microblaze-static` | IoT botnet ELFs for MicroBlaze |
| `bot-mips-uclibc-static`, `bot-nios2-dynamic`, `bot-openrisc-static` | IoT botnet ELFs for MIPS (uClibc), Nios II and OpenRISC |
| `bot-ppc-static`, `bot-ppc64-elfv1`, `bot-s390x-static-pie` | Botnet ELFs for PowerPC, PowerPC64 (ELFv1) and s390x |
| `bot-sh-uclibc-static`, `bot-xtensa-dynamic` | IoT botnet ELFs for SuperH (uClibc) and Xtensa |
| `bot-wince-arm`, `bot-wince-thumb` | Windows CE PE malware for ARM and Thumb |
| `wince-mips.exe`, `winnt-ppc.exe` | PE malware for Windows CE MIPS and Windows NT PowerPC |
| `chained-fixups-ios-arm64` | iOS A64 executable linked with chained fixups, labelled both hostile and benign by its source corpus. A layout fixture only (no golden or rizin listing), read by `layout::tests::chained_fixup_imports_agree_with_the_symbol_table` |

Each fixture's `.md` holds its SHA-256 and source.
