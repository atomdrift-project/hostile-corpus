# hostile-corpus

Live malware and other hostile samples that atomdrift's tests need but its
repositories do not ship. Keeping them here keeps working malware out of every
code checkout, where on-access scanners would quarantine it and packagers would
reject the repository. Keep this repository private.

> **Warning: this repository holds live malware.** Every sample is stored
> compressed or encoded, so nothing here runs as stored, but a decoded sample
> will. Never run, install, import or open a decoded sample outside an isolated
> analysis machine. Antivirus software may flag or quarantine these files.

## Layout

One directory per repository whose tests read it, then one directory per file
format. Each directory's `README.md` indexes its samples, with SHA-256 and
provenance, beside per-sample notes (`NAME.md`).

| Directory | Read by | Stored as | Layout |
|---|---|---|---|
| [`binform/`](binform/README.md) | binform's function-recovery tests | zstd (`NAME.zst`), with golden and rizin listing | flat, as in binform's `testdata/` |
| [`cleave/`](cleave/README.md) | cleave's unit and integration tests | XOR 0x42 (`NAME_xor_0x42_encoded`) | `cab/ chm/ dos-boot/ dos-com/ macho/ script/` |
| [`filefacts/`](filefacts/README.md) | filefacts' unit and integration tests | zstd (`NAME.zst`) | `cfml/ chm/ dos-boot/ dos-com/ macho/ php/ rtf/ scpt/ shell/ vbs/` |
| [`scan/`](scan/README.md) | scan's LLM grading test and tuning scripts | xz (`NAME.xz`) | `llm/{hostile,suspicious,benign}/`, `tools/` |
| [`stng/`](stng/README.md) | stng's unit, integration and golden tests | gzip (`NAME.gz`) | `elf/ fragments/ macho/ nsis/ pe/ script/` |

Each repository decodes its own format in memory. A test names a sample by its
path inside that repository's directory (`macho/gapi-update.macho` for cleave),
never by a path in the code repository. binform is the exception, since it
looks for a fixture by name in its own `testdata/` before looking here.

## How tests find it

Every repository reads `HOSTILE_CORPUS`, defaulting to `../hostile-corpus`, a
checkout beside its own:

```sh
HOSTILE_CORPUS=/path/to/hostile-corpus cargo test
```

Without the corpus, a test that needs a sample prints a skip line and passes,
so a checkout without it still builds and tests, without that coverage.
cleave's `CLEAVE_TEST_REQUIRE_FIXTURES=1` turns a missing sample into a
failure. scan's grading test is `#[ignore]`d and also needs the LLM endpoint;
see [`scan/README.md`](scan/README.md).

## Adding a sample

1. Put it under the directory of the repository whose test reads it, in the
   directory for its file format (create one if none fits; name it after the
   format, never after "malware" or a technique).
2. Store it the way that repository expects (table above). Never commit a
   raw sample.
3. Record its SHA-256 (of the decoded file), origin and what the test asserts
   in that directory's `README.md` or a `NAME.md` beside it.

## Samples in more than one directory

Each repository keeps its own copy, in its own encoding, so it does not depend
on another repository's layout. The same file appears in:

| SHA-256 (decoded) | Copies |
|---|---|
| `30c99015f9c4…` | `cleave/macho/xor_fat_dropper.macho`, `stng/macho/xor_fat_dropper.macho` |
| `87c5d0c93b80…` | `filefacts/macho/macho-darwin-variant-symbols.dylib`, `stng/macho/libffmpeg_3cx_x64_xor` |
| `a4c3c55d1ca3…` | `filefacts/macho/lcg_xor_executable_constants.macho`, `stng/macho/arm64_lcg_xor_universal.macho` |
| `d5cb77880c6c…` | `cleave/dos-com/anton-97`, `filefacts/dos-com/anton-97` |
| `f07c78bef2de…` | `cleave/dos-boot/shimmer.d`, `filefacts/dos-boot/shimmer-boot-sector.d` |

## License

Malware samples are third-party works with no license. They are not covered
by any atomdrift license and are kept unmodified, solely as inert input for
static-analysis tests. Benign third-party files in `scan/llm/benign/` keep
their upstream licenses and may not be redistributable.
