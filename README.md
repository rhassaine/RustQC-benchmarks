# RustQC Benchmarks

[![nf-test](https://img.shields.io/badge/unit_tests-nf--test-337ab7.svg)](https://www.nf-test.com)
[![Nextflow](https://img.shields.io/badge/version-%E2%89%A525.10.4-green?style=flat&logo=nextflow&logoColor=white&color=%230DC09D)](https://www.nextflow.io/)

Validation suite for [RustQC](https://github.com/seqeralabs/RustQC) -- comparing its outputs against the upstream bioinformatics tools it reimplements.

## What this repo does

RustQC reimplements common RNA-seq QC tools in Rust. This repository:

1. **Generates reference outputs** from the original upstream tools (RSeQC, dupRadar, featureCounts, Qualimap, preseq, samtools)
2. **Runs RustQC** on the same input data
3. **Compares outputs** between RustQC and upstream tools, with per-tool tolerance rules
4. **Tracks regressions** via nf-test snapshots -- if RustQC output changes, the snapshot test fails

All upstream tools are run via standard [nf-core modules](https://nf-co.re/modules), so reference outputs match what users get from [nf-core/rnaseq](https://nf-co.re/rnaseq).

### Tools compared (RNA suite)

| RustQC output       | Upstream tool                                                                                                                                     | Comparison                                                                 |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| dupRadar            | [dupRadar](https://bioconductor.org/packages/dupRadar/) (R/Bioconductor)                                                                          | md5 (matrix); intercept/slope at 1e-7 relative                             |
| featureCounts       | [Subread featureCounts](http://subread.sourceforge.net/)                                                                                          | Exact (per-gene table incl. exon lists, summaries, biotypes)               |
| samtools            | [samtools](http://www.htslib.org/) stats / flagstat / idxstats                                                                                    | md5 (flagstat, idxstats); stats exact except `#` comment lines             |
| bam_stat            | [RSeQC bam_stat.py](http://rseqc.sourceforge.net/)                                                                                                | md5                                                                        |
| infer_experiment    | [RSeQC infer_experiment.py](http://rseqc.sourceforge.net/)                                                                                        | md5                                                                        |
| read_duplication    | [RSeQC read_duplication.py](http://rseqc.sourceforge.net/)                                                                                        | md5                                                                        |
| read_distribution   | [RSeQC read_distribution.py](http://rseqc.sourceforge.net/)                                                                                       | md5                                                                        |
| junction_annotation | [RSeQC junction_annotation.py](http://rseqc.sourceforge.net/)                                                                                     | md5 (BED, XLS), exact text (Interact BED, log)                             |
| junction_saturation | [RSeQC junction_saturation.py](http://rseqc.sourceforge.net/)                                                                                     | Exact: x axis, 100% points, all = known + novel                            |
| inner_distance      | [RSeQC inner_distance.py](http://rseqc.sourceforge.net/)                                                                                          | md5                                                                        |
| tin                 | [RSeQC tin.py](http://rseqc.sourceforge.net/)                                                                                                     | md5 (tin.xls, summary)                                                     |
| split_bam           | [RSeQC split_bam.py](http://rseqc.sourceforge.net/)                                                                                               | md5 (counts, in the pipeline on a region BED made from the GTF)            |
| gene_body_coverage  | [RSeQC geneBody_coverage.py](http://rseqc.sourceforge.net/)                                                                                       | md5, on a BED12 of RustQC's one-transcript-per-gene set                    |
| read_gc             | [RSeQC read_GC.py](http://rseqc.sourceforge.net/)                                                                                                 | Exact rows (sorted by GC%: read_GC.py writes dict order)                   |
| bigwig              | [bedtools genomecov](https://bedtools.readthedocs.io/) 2.31.1 + [bedClip + bedGraphToBigWig](https://genome.ucsc.edu/goldenPath/help/bigWig.html) | Exact intervals: bigWig decoded to bedGraph, nf-core/rnaseq's three chains |
| qualimap            | [Qualimap rnaseq](http://qualimap.conesalab.org/)                                                                                                 | md5 (profiles), exact results (tied junction motifs as sets)               |
| preseq              | [preseq lc_extrap](http://smithlabresearch.org/software/preseq/)                                                                                  | md5 (Linux)                                                                |

The exact rules and their reasons are in [tests/README.md](tests/README.md#comparison-methods--tolerances).

Besides the clean STAR BAMs, the datasets include a synthetic edge-case BAM (supplementary records with SA tags, secondary, QC-fail, unmapped, reads without qualities, `=`/`X` CIGARs, ...) and the tests check CRAM 3.0, CRAM 3.1 and SAM input against the BAM run; see [tests/DATASETS.md](tests/DATASETS.md#edge-case-dataset). The pipeline takes one sample (`--bam`) or a samplesheet (`--input`, one row per sample, single-end allowed).

## How it works

The tests use [nf-test](https://www.nf-test.com). The per-tool tests below run on the small chr6
dataset; the dataset-driven tests run the same checks on every dataset in `tests/datasets.yml`.

### GTF→BED conversion

Both BAM and GTF are required inputs. The pipeline automatically derives a BED gene model from the GTF annotation using the **GTF2BED** local module. This BED file is used by the upstream RSeQC Python tools that require a BED gene model (read_distribution, inner_distance, junction_annotation, junction_saturation, infer_experiment, tin). RustQC does not need a BED file — it works directly from the GTF annotation.

### Upstream tests (`tests/rna/upstream/`)

Each test runs one nf-core module (e.g. `RSEQC_BAMSTAT`) against the small test dataset and snapshots the output. This captures what the upstream tool produces so we can detect if _upstream_ changes.

### RustQC tests (`tests/rna/rustqc/`)

Each test runs the `RUSTQC_RNA` process and does two things:

1. **Cross-comparison** (tag `crosscheck`) -- compares RustQC output against the upstream reference files in `snapshots/rna/small/`, with the per-tool rules in the table above
2. **Regression snapshot** (tag `regression`) -- calls `snapshot()` on the RustQC output, so any future change to RustQC output is caught

RustQC output files are found by **suffix pattern** (e.g. `endsWith('bam_stat.txt')`), making the tests resilient to output directory structure changes.

### Dataset-driven tests (`tests/rna/matrix/`, `tests/rna/regression/`)

`tests/datasets.yml` lists the datasets (nf-core test data at pinned commits, md5-checked) and what
is expected of each tool on each. The matrix test runs RustQC once per dataset and crosschecks every
tool against that dataset's upstream references (`snapshots/rna/<id>/`), with the per-tool checks in
`tests/lib/checks/`. The release regression compares the current RustQC with its last release, file
by file. Details: [tests/DATASETS.md](tests/DATASETS.md).

## Repository layout

```
test-data/rna/small/          Small test BAM + annotations (~7 MB, committed)
snapshots/rna/<id>/           Upstream references of each dataset in tests/datasets.yml (generated, see below)
snapshots/rna/small/          Reference outputs of the small chr6 dataset (committed, plots gitignored)
  dupradar/                     Upstream dupRadar output
  featurecounts/                Upstream featureCounts output
  rseqc/                        Upstream RSeQC output, one subdir per tool
    bam_stat/                     bam_stat.txt
    infer_experiment/             infer_experiment.txt
    read_distribution/            read_distribution.txt
    read_duplication/             pos.DupRate.xls, seq.DupRate.xls, ...
    inner_distance/               inner_distance.txt, inner_distance_freq.txt, ...
    junction_annotation/          junction.bed, junction.xls, ...
    junction_saturation/          junctionSaturation_plot.r
  rustqc/                       A copy of RustQC output for reference; no test reads it
tests/
  datasets.yml                The dataset manifest (inputs, expectations, release-regression settings)
  lib/checks/                 The checks library (package `checks`): one class per tool
                              (BamStat, DupRadar, Tin, ...), plus ExactCompare, CompareUtils,
                              ReleaseRegression, FullsizeCompare and the other shared checks
  lib/datasets/               Reads tests/datasets.yml
  lib/CompareUtils.groovy,    Unqualified aliases of checks.CompareUtils and checks.ExactCompare,
  lib/ExactCompare.groovy       kept on purpose so tests can call them without an import
  rna/upstream/               nf-test files, one per upstream tool (and variant)
  rna/rustqc/                 nf-test files, one per RustQC tool output (plus input formats)
  rna/matrix/                 Dataset matrix, --threads and dupRadar sanity tests
  rna/regression/             Release regression against the last RustQC release
  rna/refgen/                 Generates the upstream references (only with RUSTQC_REFGEN=1)
  rna/pipeline.nf.test        Smoke test for the full workflow
modules/local/rustqc_rna.nf  RustQC Nextflow process definition
modules/local/gtf2bed/       GTF2BED module (converts GTF to BED gene model)
modules/local/fullsize_compare/  Full-size run comparison module
bin/gtf2bed                  GTF2BED conversion script
modules/nf-core/              23 nf-core modules (upstream tools: dupradar, qualimap, rseqc/*, subread,
                              samtools/*, preseq, picard, STAR, gunzip, multiqc)
workflows/rustqc-benchmarks.nf  Main pipeline workflow
workflows/benchmark.nf       Benchmark mode (--benchmark): timed traditional vs RustQC run
bin/benchmark.sh, bin/benchmark_report.py  A/B/B/A driver and the table/CSV/JSON report
conf/benchmark.config        The `benchmark` profile: pinned GM12878 inputs, one task at a time
conf/
  rna_test.config             Small dataset parameters
  rna_test_full.config        GM12878 BAM from the nf-core/rnaseq megatests (S3) with an iGenomes GRCh37 GTF;
                              not run in CI (the nf-test large set is described in tests/DATASETS.md)
  modules.config              Per-module publishDir and ext.args settings
```

## Benchmark mode (the RustQC speed numbers)

`--benchmark` (`workflows/benchmark.nf`) produces the speed table of RustQC's
[benchmark details](https://github.com/seqeralabs/RustQC/blob/main/docs/src/content/docs/rna/benchmark-details.mdx)
page (RustQC issue #227). It runs the traditional tools and RustQC on the **same** pinned BAM and
GTF, and takes wall time, CPU time and peak RSS of every task from Nextflow's trace.

```bash
# 3 repeats of each arm in the order A B | B A | A B (A = traditional, B = RustQC), then the report
bin/benchmark.sh --outdir results/bench --repeats 3 -P benchmark,docker
# parallel machines rotate the order: one with --start A, another with --start B
bin/benchmark.sh --outdir results/bench --repeats 4 --start B -P benchmark,conda
# one run of one arm (what bin/benchmark.sh calls for each slot)
nextflow run . --benchmark --benchmark_arm rustqc -profile benchmark,docker --outdir results/one
```

Outputs, in `--outdir`: `benchmark_table.md` (the docs' table, median (min - max) over runs, plus
CPU time, peak RSS, per-step resources, the runs in execution order and the environment),
`benchmark_runs.csv` (one row per task), `benchmark_summary.csv` (min/median/max per step and arm)
and `benchmark.json` (the same plus environment and parameters). `bin/benchmark_report.py --dir <outdir>`
rebuilds them from the `slot_NN_<arm>/pipeline_info/execution_trace_*.txt` files.

**What is timed** (`workflows/benchmark.nf`), as in the docs table: samtools index, idxstats,
flagstat, stats, samtools sort -n (for Qualimap), GTF to BED, featureCounts, RSeQC (infer_experiment,
inner_distance, bam_stat, junction_annotation, junction_saturation, read_distribution,
read_duplication, TIN), Qualimap rnaseq, dupRadar, preseq lc_extrap, against one `rustqc rna` run
with every output on. The modules, containers/conda environments and `ext.args` are this repository's
(`conf/modules.config`, the arguments of nf-core/rnaseq); versions are in the table at the top of the docs page.

**Differences from the AWS run behind the docs (2026-03-09)**, stated so the numbers are read correctly:

- Those numbers came from a full nf-core/rnaseq run. Here the same tools run through this
  repository's modules (same versions, arguments and labels), but not the pipeline itself.
- The `benchmark` profile runs **one task at a time** (`executor.queueSize = 1`), so every wall time
  is undisturbed, and the "sequential total" is the sum of the steps, as in the docs. Real pipelines
  overlap tools; TIN alone still bounds their wall time.
- The index RustQC reads is setup, not counted for RustQC, as the docs table shows no RustQC index
  time. The traditional arm times its own `samtools index`.
- MultiQC and the second (`-g gene_id`) featureCounts of the comparison workflow are not run.
- Wall = trace `realtime` (the script only, no staging); CPU time = `realtime * %cpu`; peak RSS = trace
  `peak_rss`. Threads: each upstream tool gets the CPUs of its nf-core label (`conf/base.config`:
  process_single 1, process_low 2, process_medium 6, process_high 12), RustQC gets
  `--benchmark_rustqc_threads` (12). The `cpus` column of the per-step table and the environment
  section record them, with the CPU model and memory of the machine.
- The docs do not say which thread counts the AWS run used.

**Inputs.** GM12878 REP1, paired-end, reverse-stranded, ~186M reads: the nf-core/rnaseq megatests
`GM12878_REP1.markdup.sorted.bam` (12,154,327,040 bytes), downloaded once and md5-verified into
`<outdir>/inputs` (md5 pinned in `conf/benchmark.config`, also written to `benchmark_params.json`). **The BAM is aligned to GRCh37** (Ensembl
names, chr1 = 249,250,621 bp, STAR 2.6.1d), not GRCh38, and goes with the iGenomes Ensembl GRCh37
`genes.gtf` (63,677 genes, which is the gene count the docs quote). The `results-<hash>` folder of the megatests bucket is not a permanent location: keep a
mirror of the BAM and point `--bam-url` at it if it disappears.

**Smoke test.** `nf-test test --tag benchmark` runs both arms once on the small chr6 dataset and checks
the shape (rows, columns, keys) of the table, CSV and JSON, not any timing. It needs Docker, like the
other RustQC tests.

**Running without containers** (e.g. in a Kubernetes pod): `-P benchmark,conda` uses the conda
environments of the modules; put a `rustqc` built from the commit to measure on `PATH`
(`cargo install --locked --git https://github.com/seqeralabs/RustQC --rev <sha>`). Conda builds of
the tools can differ in speed from the biocontainers; the table's environment says which was used.

## Prerequisites

- [Nextflow](https://www.nextflow.io/) >= 25.10.4
- [nf-test](https://www.nf-test.com) 0.9.5 (the version CI uses)
- Docker (or Singularity/Apptainer)

## Running the tests

The `nf-test.config` already sets the `test,docker` profiles, so no `--profile` flag is needed.

### Run all RNA tests

```bash
nf-test test --tag rna
```

This runs the small dataset set. The large set needs `RUSTQC_DATASET_SETS=large` (or `all`); see
[tests/DATASETS.md](tests/DATASETS.md#running).

### Run by tag

```bash
# All upstream reference tests
nf-test test --tag upstream

# All RustQC comparison tests
nf-test test --tag rustqc

# A single tool (runs both upstream + rustqc for that tool)
nf-test test --tag bam_stat

# Every dataset-driven test for one dataset
nf-test test --tag ds_sc_se_rev

# Everything tagged rna
nf-test test --tag rna
```

### Run with verbose output

```bash
nf-test test --tag rna --verbose
```

### Available tags

Every test has multiple tags so you can slice in different ways:

| Tag                                                      | What it selects                                                                            |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `upstream`                                               | The 20 upstream nf-core module tests (`tests/rna/upstream/`), plus the pipeline smoke test |
| `crosscheck`                                             | The 20 RustQC comparison tests (`tests/rna/rustqc/`)                                       |
| `regression`                                             | The RustQC snapshot tests in `tests/rna/rustqc/` (18 of the 20 files)                      |
| `rustqc`                                                 | `tests/rna/rustqc/`, the dataset matrix and the release regression                         |
| `matrix`, `release_regression`, `refgen`                 | The dataset-driven tests ([tests/DATASETS.md](tests/DATASETS.md))                          |
| `ds_<id>`, `large`, `pe`, `se`, ...                      | One dataset, a dataset set or an axis of the matrix (from `tests/datasets.yml`)            |
| `rna`                                                    | Every RNA test                                                                             |
| `small`                                                  | The small chr6 dataset tests                                                               |
| `bam_stat`, `dupradar`, `featurecounts`, `qualimap`, ... | Both upstream + rustqc tests for that tool                                                 |
| `pipeline`                                               | Pipeline smoke and snapshot tests                                                          |

The manual CI run (`nf-test.yml`, input `test_mode`) runs one of `regression`, `crosscheck`,
`upstream`, `matrix`, `release_regression`, `large`, `refgen` or `fullsize_smoke`, or `all`.

## Running the pipeline directly

The Nextflow pipeline can also be run standalone (e.g. on Seqera Platform for benchmarking):

```bash
# RustQC only (default)
nextflow run main.nf -profile rna_test,docker

# Upstream tools only
nextflow run main.nf -profile rna_test,docker --run_upstream --run_rustqc false

# Both
nextflow run main.nf -profile rna_test,docker --run_upstream
```

### Running on Seqera Platform

Launch the pipeline from Seqera Platform using the pre-configured test profiles.
Both profiles set `strandedness = 'reverse'` (matching the library prep of the bundled test data).

**Small test** (local test data, ~7 MB BAM):

```
Pipeline:    https://github.com/seqeralabs/rustqc-benchmarks
Revision:    main
Profile:     rna_test,docker
Parameters:  --run_upstream true
```

**`rna_test_full`** (GM12878 markdup-sorted BAM from the nf-core/rnaseq megatests, ~8 GB, with the iGenomes Ensembl **GRCh37** `genes.gtf`; not run in CI, and the BAM's assembly is not checked against the GTF by this profile):

```
Pipeline:    https://github.com/seqeralabs/rustqc-benchmarks
Revision:    main
Profile:     rna_test_full,docker
Parameters:  --run_upstream true
```

> **Strandedness is not auto-detected for a BAM input.**
> With `--bam`, the pipeline takes a pre-aligned BAM, so there is no Salmon-based strandedness
> inference like nf-core/rnaseq. The test profiles default to `reverse`.
> Only the full-size run (`--fullsize`, [tests/DATASETS.md](tests/DATASETS.md#full-size-tier)) infers it, from
> RSeQC `infer_experiment.py` on the BAM it aligns.
> When running with your own BAM, set `--strandedness` to match your library prep
> (`reverse`, `forward`, or `unstranded`) — this affects Qualimap, dupRadar, and RustQC output.

### Key parameters

| Parameter         | Default                         | Description                                  |
| ----------------- | ------------------------------- | -------------------------------------------- |
| `--run_rustqc`    | `true`                          | Run RustQC                                   |
| `--run_upstream`  | `false`                         | Run upstream reference tools                 |
| `--rustqc_image`  | `ghcr.io/seqeralabs/rustqc:dev` | RustQC Docker image                          |
| `--bam` / `--bai` | _(from profile)_                | Input BAM and index **(required)**           |
| `--gtf`           | _(from profile)_                | GTF annotation file **(required)**           |
| `--sample_id`     | _(BAM base name)_               | Sample identifier (used in output filenames) |
| `--paired`        | `true`                          | Paired-end data                              |
| `--strandedness`  | `unstranded`                    | Library strandedness                         |
| `--outdir`        | _(none)_                        | Output directory **(required)**              |

## Updating snapshots

### After an intentional RustQC change

```bash
# Per-tool snapshots (tests/rna/rustqc/*.nf.test.snap)
nf-test test --tag regression --update-snapshot

# Dataset matrix snapshot (add RUSTQC_DATASET_SETS=large for the large set)
nf-test test --tag matrix --update-snapshot

# Pipeline snapshot
nf-test test tests/default.nf.test --update-snapshot

# Review the diff
git diff '*.nf.test.snap'
```

The release regression has no snapshot. A deliberate difference from the last RustQC release goes
in `release_regression.accepted_differences` in `tests/datasets.yml`, with its reason
([tests/DATASETS.md](tests/DATASETS.md#release-regression)).

### After an upstream tool update

```bash
# Upstream snapshots
nf-test test --tag upstream --update-snapshot

# Upstream references of every dataset, snapshots/rna/small/ included
RUSTQC_REFGEN=1 RUSTQC_DATASET_SETS=all nf-test test --tag refgen
```

On GitHub, the manual nf-test run with test mode `refgen` does the same and uploads the
references as an artifact ([tests/DATASETS.md](tests/DATASETS.md#upstream-references)). Three
sets of references are not generated, because no check in the library reads them: the
featureCounts biotype table (`snapshots/rna/small/featurecounts/`), featureCounts `-M`/`-O`
(`snapshots/rna/small/featurecounts_mo/`) and the extra split_bam BEDs
(`snapshots/rna/small/rseqc/split_bam/`). Update those by hand; the last two have a README that
says how they were made. Then run `nf-test test --tag crosscheck` and `nf-test test --tag matrix` to check that
RustQC still matches.

## Comparison library

The checks live in `tests/lib/checks/` (package `checks`): one class per tool, used by the matrix
test and the full-size run, plus the shared helpers: `ExactCompare` (line-by-line comparison with
nothing trimmed) and `CompareUtils` (`tsvMatch`, `textMatch`, `fileMinSize` and the bigWig
decoding). `tests/lib/CompareUtils.groovy` and
`tests/lib/ExactCompare.groovy` are intentional re-exports, so per-tool tests can call them
without an import. See [tests/README.md](tests/README.md#shared-utilities) for the helpers and
[tests/DATASETS.md](tests/DATASETS.md#shared-checks-library) for the per-tool checks.

## Adding a new benchmark suite

This repo is organized by RustQC subcommand. To add a new suite (e.g. `rustqc dna`):

1. Create `modules/local/rustqc_dna.nf`
2. Install relevant nf-core modules (`nf-core modules install ...`)
3. Add test data to `test-data/dna/small/`
4. Add `conf/dna_test.config` with input paths
5. Write upstream tests in `tests/dna/upstream/`
6. Run upstream tests, copy outputs to `snapshots/dna/small/`
7. Write RustQC comparison tests in `tests/dna/rustqc/`
8. Extend the workflow or create `workflows/dna.nf`

Nothing in the RNA suite is touched.

## Credits

Built with the [nf-core](https://nf-co.re) pipeline template and community modules.

> Philip Ewels, Alexander Peltzer, Sven Fillinger, Harshil Patel, Johannes Alneberg, Andreas Wilm, Maxime Ulysse Garcia, Paolo Di Tommaso & Sven Nahnsen.
> _Nat Biotechnol._ 2020 Feb 13. doi: [10.1038/s41587-020-0439-x](https://dx.doi.org/10.1038/s41587-020-0439-x).
