# WGS Pipeline Optimization v2

A reproducible project for benchmarking and optimizing whole-genome sequencing workflows on a modern Linux/WSL2 system.

## Current stage

**Stage A: HG002 full-genome alignment benchmark**

- Dataset: HG002, 1 million paired-end read pairs
- Read length: 151 bp per mate
- Reference: Ensembl GRCh38 primary assembly, release 113
- Aligner: BWA-MEM 0.7.17
- BAM processing: SAMtools 1.19.2

## Initial baseline

| Metric | Result |
|---|---:|
| BWA threads | 2 |
| SAMtools sort threads (`-@`) | 1 |
| Wall-clock runtime | 559.42 seconds |
| Peak resident memory | 5,477,472 KB (~5.22 GiB) |
| Primary reads mapped | 99.64% |
| Properly paired reads | 97.74% |
| BAM integrity check | Passed |

See `reports/HG002_fullgenome_baseline.md` for details.

These measurements are from one run. Repeated experiments are required before drawing conclusions about optimal settings. Mapping statistics are not a substitute for truth-set accuracy evaluation.

## Project structure

- `benchmarks/` — benchmark tables and measurements
- `scripts/` — reproducible scripts
- `results/` — compact results and summaries
- `logs/` — execution logs and resource measurements
- `reports/` — experiment documentation
- `environment_versions.txt` — software environment

## Data policy

Raw FASTQ datasets, reference genomes, indexes, and large alignment files are kept locally and excluded from Git. The repository stores scripts, documentation, compact benchmark results, and selected logs.

## Reproducibility

For every experiment, record the input dataset, reference build and provenance, exact commands, software versions, thread settings, runtime, memory usage, output checksums, and validation results.
