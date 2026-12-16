# seqeralabs/rustqc-benchmarks: Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v1.0.0 - [date]

Initial release of seqeralabs/rustqc-benchmarks, created with the [nf-core](https://nf-co.re/) template.

### `Added`

- Benchmark mode (`--benchmark`, `bin/benchmark.sh`, `bin/benchmark_report.py`): times the traditional tools and RustQC on the same BAM and GTF, and writes a table, CSVs and JSON ([#80](https://github.com/seqeralabs/RustQC-benchmarks/pull/80))
- Full-size test on a real whole-transcriptome library (HCC1395 tumour WTS), run by hand on Seqera Platform before RustQC releases ([#59](https://github.com/seqeralabs/RustQC-benchmarks/pull/59)). It compares every tool with its upstream tool, and shards TIN and geneBody_coverage over the BED ([#84](https://github.com/seqeralabs/RustQC-benchmarks/pull/84))
- Dataset-driven tests: the `tests/datasets.yml` manifest with seven more nf-core datasets, a matrix test that crosschecks every tool on each dataset, a release regression against the last RustQC release, and the shared checks library in `tests/lib/checks/` ([#58](https://github.com/seqeralabs/RustQC-benchmarks/pull/58))
- TIN, inner_distance, Qualimap and preseq crosschecks on every dataset, a `--threads` check, and a dupRadar sanity check ([#83](https://github.com/seqeralabs/RustQC-benchmarks/pull/83))
- bigWig, geneBody_coverage, read_GC and split_bam compared with the upstream tools; an edge-case dataset, CRAM 3.0/3.1 and SAM input tests, and samplesheet input (`--input`) ([#81](https://github.com/seqeralabs/RustQC-benchmarks/pull/81))
- bigWig coverage-track nf-test (`tests/rna/rustqc/bigwig.nf.test`), checked against `bedtools genomecov` + `bedClip` references after decoding each track to bedGraph ([#28](https://github.com/seqeralabs/RustQC-benchmarks/pull/28))
- split_bam and featureCounts `-M`/`-O` tests ([#51](https://github.com/seqeralabs/RustQC-benchmarks/pull/51))
- Qualimap rnaseq upstream module with a name-sorted BAM (via `SAMTOOLS_SORT_QUALIMAP`)
- GTF2BED local module (`modules/local/gtf2bed/`, `bin/gtf2bed`) to derive the BED gene model from the GTF
- Shared `ch_bed` channel for every BED-dependent upstream RSeQC tool (read_distribution, inner_distance, junction_annotation, junction_saturation, infer_experiment, tin)

### `Changed`

- Per-tool crosschecks are exact where RustQC matches upstream, with the measured allowances removed ([#52](https://github.com/seqeralabs/RustQC-benchmarks/pull/52), [#57](https://github.com/seqeralabs/RustQC-benchmarks/pull/57))
- dupRadar intercept/slope are compared at 1e-7 relative ([#71](https://github.com/seqeralabs/RustQC-benchmarks/pull/71))
- Snapshots re-recorded after RustQC parity fixes ([#55](https://github.com/seqeralabs/RustQC-benchmarks/pull/55), [#56](https://github.com/seqeralabs/RustQC-benchmarks/pull/56)) and for the `-profile test` run ([#79](https://github.com/seqeralabs/RustQC-benchmarks/pull/79))
- Removed the unused `--suite`, `--rustqc_binary` and `--cores`/`--replicates` parameters ([#79](https://github.com/seqeralabs/RustQC-benchmarks/pull/79))
- dupRadar uses the nf-core module's `--autosort` option instead of a local patch ([#74](https://github.com/seqeralabs/RustQC-benchmarks/pull/74))
- Updated to nf-core template 4.2.2 ([#54](https://github.com/seqeralabs/RustQC-benchmarks/pull/54))
- Renovate replaces Dependabot ([#73](https://github.com/seqeralabs/RustQC-benchmarks/pull/73))
- Strandedness is passed to RustQC, and featureCounts groups by `gene_id` on both sides ([#2](https://github.com/seqeralabs/RustQC-benchmarks/pull/2))
- BAM indexing runs unconditionally ([#1](https://github.com/seqeralabs/RustQC-benchmarks/pull/1))
- Removed the `bed` parameter: the BED is always derived from the GTF via GTF2BED
- `--gtf` is a required parameter
- One `GUNZIP_GTF` process is shared by the upstream and RustQC branches

### `Fixed`

- The nf-test suite runs again and passes in CI ([#50](https://github.com/seqeralabs/RustQC-benchmarks/pull/50)), and every PR workflow passes ([#53](https://github.com/seqeralabs/RustQC-benchmarks/pull/53))
- Apptainer pinned to 1.5.5 and nf-test plugin downloads retried in CI ([#69](https://github.com/seqeralabs/RustQC-benchmarks/pull/69))
- Full-size run: the `fullsize` profile turns on `--fullsize` ([#60](https://github.com/seqeralabs/RustQC-benchmarks/pull/60)); dupRadar's temp files stay off Fusion and it gets an HI/name-sorted BAM ([#67](https://github.com/seqeralabs/RustQC-benchmarks/pull/67), [#68](https://github.com/seqeralabs/RustQC-benchmarks/pull/68), [#70](https://github.com/seqeralabs/RustQC-benchmarks/pull/70)); the verdict step gets a small memory request ([#72](https://github.com/seqeralabs/RustQC-benchmarks/pull/72)) and reads `status.txt` from its full path ([#77](https://github.com/seqeralabs/RustQC-benchmarks/pull/77))

### `Dependencies`

- Update all nf-core modules to the versions nf-core/rnaseq `dev` uses: samtools 1.25 (was 1.22.1), Subread featureCounts 2.1.1 (was 2.0.6), MultiQC 1.35. RSeQC 5.0.4, Qualimap 2.3, preseq 3.2.0, dupRadar 1.38.0 and Picard 3.5.0 are unchanged. Regenerate the samtools and featureCounts references; only the samtools stats `COV` section and the featureCounts version header change ([#76](https://github.com/seqeralabs/RustQC-benchmarks/pull/76))
- Follow the module interface changes: `SAMTOOLS_INDEX` emits `index`, `SAMTOOLS_SORT` and `SAMTOOLS_STATS` take `[meta, fasta, fai]`, and the Qualimap library protocol (`-p`) moves to `ext.args`, as in nf-core/rnaseq ([#76](https://github.com/seqeralabs/RustQC-benchmarks/pull/76))
- Tests: `RUSTQC_IMAGE` selects the RustQC image for every test, not only the split_bam and featureCounts `-M`/`-O` tests ([#76](https://github.com/seqeralabs/RustQC-benchmarks/pull/76))
- GitHub Actions pinned to commit SHAs and kept up to date; pre-commit Prettier bumped ([#3](https://github.com/seqeralabs/RustQC-benchmarks/pull/3), [#75](https://github.com/seqeralabs/RustQC-benchmarks/pull/75), [#78](https://github.com/seqeralabs/RustQC-benchmarks/pull/78))

### `Deprecated`
