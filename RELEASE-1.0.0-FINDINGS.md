# Release 1.0.0: findings before tagging

Handoff notes for the agent preparing the first release of `seqeralabs/rustqc-benchmarks`.
Every finding was checked against `origin/main` at `9aec274` (merge of #84, 2026-12-16), where
CI (`Run nf-test`) is green and no PRs are open. Line numbers refer to that commit.

**Delete this file before the release PR is merged.** It is a work list, not documentation.

## Already fixed on main: do not redo

These came up in an earlier review of a stale checkout and are resolved:

- Upstream tool versions are collected. `workflows/rustqc-benchmarks.nf` mixes each nf-core
  module's `versions_*` output into `ch_version_tuples`, not the `versions` topic, on purpose:
  the topic only closes when the run ends, and MultiQC and `FULLSIZE_COMPARE` need the versions
  before that. Leave it as it is.
- `--rustqc_binary` was removed in #79.
- `RSEQC_SPLITBAM`, geneBody (`GENEBODY_SHARDED`), `RSEQC_READGC` and the bigWig references run
  in the pipeline.
- The Nextflow requirement (`>=25.10.4`) agrees across `nextflow.config`, the README and CI.

## To do in the release PR

### 1. CHANGELOG does not describe the release

`CHANGELOG.md` still heads its only section `## v1.0.0dev - [date]`, while
`nextflow.config:288` already says `version = '1.0.0'`. The section lists the bigWig test and
some early template-era work, and none of the main work since. "Update all comparison report
templates" is probably obsolete: check it before keeping it.

- Rename the section to `## v1.0.0 - <release date>`. nf-core lint checks that the CHANGELOG
  and manifest versions agree.
- Rebuild Added / Changed / Fixed / Dependencies from the merged PRs. The ones that matter,
  newest first (`gh pr view <n> --repo seqeralabs/rustqc-benchmarks` for the details):

| PR                 | What it did                                                                                               |
| ------------------ | --------------------------------------------------------------------------------------------------------- |
| #84                | Full-size release run: every tool against upstream on a real 53M-pair WTS BAM                             |
| #83                | TIN, inner_distance, Qualimap and preseq checked against upstream on every dataset; `--threads` check     |
| #82                | Accept the preseq changes from RustQC #266 in the release regression                                      |
| #81                | bigWig, geneBody_coverage, read_GC and split_bam compared with upstream; edge-case and input-format tests |
| #80                | Reproducible upstream-vs-RustQC benchmark mode (`bin/benchmark.sh`, `bin/benchmark_report.py`)            |
| #79                | Refresh the `-profile test` snapshot; tidy stale notes and params                                         |
| #76                | Reference tools on the nf-core/rnaseq dev versions (samtools 1.25, Subread 2.1.1)                         |
| #74                | nf-core dupradar `--autosort` replaces the local patch                                                    |
| #73                | Dependabot dropped for Renovate                                                                           |
| #71                | dupRadar intercept/slope compared at 1e-7 relative                                                        |
| #67, #68, #70      | dupRadar reference sanity check; Rsubread temp files off Fusion; HI/name-sorted full-size input           |
| #59, #60           | Full-size HCC1395 test on Seqera Platform, run before releases                                            |
| #58                | Dataset-driven tests on seven more nf-core datasets (`tests/datasets.yml`, `tests/DATASETS.md`)           |
| #57                | Per-tool crosschecks compared exactly (`tests/lib/checks/ExactCompare.groovy`)                            |
| #52                | Crosschecks tightened to the measured agreement; upstream test drift fixed                                |
| #51                | split_bam and featureCounts `-M`/`-O` tests                                                               |
| #54                | nf-core template 4.2.2                                                                                    |
| #50, #53, #69, #75 | CI: suite runs and passes again; every PR workflow passes; Apptainer pinned; Actions bumped               |

### 2. RustQC is pinned to the moving `:dev` tag

The default RustQC image is `ghcr.io/seqeralabs/rustqc:dev` in five places:

- `nextflow.config:56` (`rustqc_image`)
- `modules/local/rustqc_rna.nf:15` (fallback in `container`)
- `modules/local/rustqc_rna_profile.nf:4` (same)
- `tests/nextflow.config:14` (default when `RUSTQC_IMAGE` is unset)
- `tests/rna/rustqc/rustqc_extra_args.config:11` (same)

The full-size workflow resolves the image to a digest and records it in its report. The nf-test
snapshots do not say which RustQC they were recorded against, so a tagged release of this suite
does not name the RustQC version it validates.

**Decision for the user:** which RustQC release tag the 1.0.0 suite validates. Once it is
known, set that tag (or its digest) as the default in all five places, and say in the CHANGELOG
and README which RustQC version the snapshots belong to. Do not guess the tag.

**Decide this together with RustQC-benchmarks#85**, which moves
`release_regression.baseline_image` to `rustqc:v1.0.0` (drafted on the fork branch
`rhassaine/RustQC-benchmarks:feat/baseline-v1.0.0`). If the default image is also `v1.0.0`,
`ReleaseRegression.assertBaselineVersion` (`tests/lib/checks/ReleaseRegression.groovy:110`)
fails, because it asserts that the baseline and current runs used different binaries. The
regression test only means something when the current image is newer than the baseline. So
either CI keeps setting `RUSTQC_IMAGE` to `:dev` for the regression tests, or the pinned default
and the baseline move at different times. Today `nf-test.yml` sets no `RUSTQC_IMAGE` for the
nf-test jobs, so they take the default from `tests/nextflow.config:14`: pinning that default to
`v1.0.0` while the baseline is `v1.0.0` would fail the regression test in CI.

### 3. README is partly stale

- `README.md:215-216`: the tags table says "All 9 upstream nf-core module tests" and "All 9
  RustQC comparison tests". Count the files under `tests/rna/upstream/` and `tests/rna/rustqc/`
  and say what each tag selects now (the dataset-driven tests included). Check the tags table
  against the tags the tests actually carry, including `regression` and `crosscheck`, which the
  `nf-test.yml` dispatch modes use.
- `README.md:88` and `README.md:343-383`: the layout and the "CompareUtils reference" section
  describe `tests/lib/CompareUtils.groovy` as the comparison library. It is now a thin alias:
  the implementation is `tests/lib/checks/CompareUtils.groovy` (package `checks`), and the
  crosschecks mostly use `ExactCompare.exactMatch` and the per-tool classes in
  `tests/lib/checks/` (`BamStat`, `DupRadar`, `FullsizeCompare`, ...). The README never mentions
  `ExactCompare` or the `checks` library. Describe the library as it is, or point to
  `tests/README.md`, which already covers `ExactCompare`. The two top-level files
  (`tests/lib/CompareUtils.groovy`, `tests/lib/ExactCompare.groovy`) are intentional
  re-exports so tests can call the classes without an import: keep them.
- `README.md:282-341` ("Updating snapshots") describes copying `snapshots/rna/small/` files
  out of `.nf-test/tests/<hash>/...` by hand. The references now cover the datasets in
  `tests/datasets.yml`. Bring the procedure up to date. A script that finds the latest outputs
  and copies them to the right names would be better than a longer manual list, but it is
  optional for the release.

### Drafts for items 1 and 3

Fork branch `rhassaine/RustQC-benchmarks:docs/release-1.0.0` has a CHANGELOG rebuilt from every
merged PR (date left as `[date]`) and the README and `tests/README.md` fixes above, including
the three reference sets that refgen does not generate (featureCounts biotypes, featureCounts
`-M`/`-O`, the extra split_bam BEDs). Material for the release PR, not a PR itself.

### Also found, not yet fixed anywhere

- `nextflow_schema.json`: the `benchmark_options` group also holds `sample_id`, `paired`,
  `strandedness`, `run_rustqc`, `run_upstream`, `tin_shards` and `genebody_shards`, so `--help`
  and the Platform launch form show core inputs under "Benchmark options".
- `snapshots/rna/small/rustqc/` (67 files) is read by no test or config (only a lint ignore at
  `.nf-core.yml:68` names it) and was last refreshed on 2026-04-02 (`e5d4843`). Delete it or
  regenerate it.

## Before tagging: the user's call, not the release PR's

### 4. The full-size run has not been done through the release workflow

`.github/workflows/fullsize-seqera.yml` is `workflow_dispatch` only, and its header says to run
it by hand before each release. Its last run was on 2026-12-04 at `c90cab2`.

The pipeline itself has run since #84 reworked it to cover every tool: the #84 branch head
`325e857`, whose tree is identical to `main` at `9aec274`, ran the full-size profile on
2026-12-16 on Google Batch (not Seqera Platform) against RustQC `:dev` `sha256:0c7cc516…`
(RustQC `main` `09b8512`), and all 19 tools matched upstream. The result is in a comment on
seqeralabs/RustQC#226. What has not happened: a run of `fullsize-seqera.yml` itself (the Platform
launch path), and any run on a RustQC release image.

Run it on the release commit with the release RustQC image as its `rustqc_image` input, not the
`:dev` default. It is a long, billed run on Seqera Platform, so only the user starts it.

### 5. No release tags exist

`git ls-remote --tags origin` lists none, so 1.0.0 is the first. Tag after the release PR and
the full-size run are both done.
