# HG002 Full-Genome Alignment — Baseline Experiment

## Input and reference

- Dataset: HG002 paired-end subset
- Read pairs: 1,000,000
- Read length: 151 bp per mate
- Reference: Ensembl GRCh38 primary assembly, release 113
- Aligner: BWA-MEM 0.7.17
- Sorter: SAMtools 1.19.2

## Configuration

- BWA: `-K 10000000 -t 2`
- SAMtools sort: `-@ 1 -m 1G`
- Output: `results/alignment/HG002_fullgenome_bwa2_sort1.bam`

## Performance

| Metric | Measured result |
|---|---:|
| Wall-clock time | 559.42 seconds |
| CPU utilization | 197% |
| Peak resident memory | 5,477,472 KB (~5.22 GiB) |
| User CPU time | 1,098.00 seconds |
| System CPU time | 8.20 seconds |
| Exit status | 0 |

## Alignment statistics

From `samtools flagstat`:

| Metric | Count |
|---|---:|
| Total records | 2,012,495 |
| Primary records | 2,000,000 |
| Supplementary records | 12,495 |
| Mapped records (all) | 2,005,371 |
| Mapped primary records | 1,992,876 |
| Properly paired | 1,954,866 |
| Singleton reads | 3,258 |
| Mates mapped to a different chromosome | 25,268 |

Primary mapping rate: 1,992,876 / 2,000,000 = approximately 99.64%.

Properly paired rate: 1,954,866 / 2,000,000 = approximately 97.74%.

## Validation

- `samtools quickcheck -v` completed without reporting an error.
- `samtools flagstat` completed successfully.
- The alignment command exited with status 0.

## Interpretation and limitations

This is the initial full-genome baseline for the current system. It is one measurement, not a repeated benchmark. The high mapping percentage describes alignment to the selected reference; it does not establish variant accuracy or biological correctness.

The experiment uses a 1-million-read-pair subset, not the complete 10x dataset. Comparisons with older chromosome-22 experiments must account for the different reference scope and computing environment.

## Next experiment

Evaluate a higher BWA thread count while keeping the reference, input reads, BWA batch parameter (`-K`), sort configuration, and validation method fixed. Check available RAM and disk space before running.
