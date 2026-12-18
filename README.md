# bobzip

**bobzip — the compression/archives category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/zlib | madler/zlib | 3a4e51569cbdf19726935cd308e69d395d051935 |
| libs/zstd | facebook/zstd | 5a241e6255d909e5bb914839a075976ed8ac224c |
| libs/lz4 | lz4/lz4 | dbf3c319f9f8afafc1ce69c56ba5f5040aef04d4 |
| libs/libarchive | libarchive/libarchive | 851d9a8bd30ad8a73bfb52529e4206f5d0c47371 |
| libs/miniz | richgel999/miniz | 347653fb1b4dec254f71cebe3b6ca40fdaeab458 |
