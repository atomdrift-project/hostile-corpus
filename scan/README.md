# scan samples

Labelled samples for grading scan's `--llm` interpretation, and the scripts
that tune it. Unlike the other directories, `llm/` is not malware only: it
holds hostile, dual-use and benign files, each with the grade an expert would
give it, because grading needs both kinds.

```
llm/
  MANIFEST.tsv     one row per sample: path, expected grade, SHA-256, format,
                   source, evidence (the header explains each column)
  hostile/         samples that should grade hostile
  suspicious/      dual-use and offensive tooling that should grade suspicious
  benign/          samples that should grade benign; includes third-party
                   software that may not be redistributed
tools/
  interpret-tune/  render and prompt tuning scripts (tune.py, shrink.py,
                   realgrade.py); each script's docstring explains its use
```

Every sample is xz-compressed (`NAME.xz`; `xz -dc` restores the original
bytes). Never run, install or import a decompressed sample.

## Using it from scan

`tests/llm_fixtures.rs` grades every sample in `llm/` against the live LLM
endpoint. It reads `$HOSTILE_CORPUS/scan/llm/` (`HOSTILE_CORPUS` defaults to
`../hostile-corpus` beside the scan checkout), needs `~/.tok/llm`, and is
`#[ignore]`d so `make test` never sends traffic to the endpoint:

```sh
make test-llm
HOSTILE_CORPUS=/path/to/hostile-corpus make test-llm
```

`SCAN_LLM_FIXTURES_DIR` points it at a different set in the same layout. See
scan's `docs/interpret-tuning.md` for the tuning procedure that uses
`tools/interpret-tune/`.
