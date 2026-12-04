# HG002 Full-Genome BWA Thread Scaling

## Experimental setup

- Dataset: HG002, 1,000,000 paired-end read pairs
- Read length: 151 bp per mate
- Reference: Ensembl GRCh38 primary assembly, release 113
- BWA: 0.7.17
- SAMtools: 1.19.2
- BWA batch size: -K 10000000
- SAMtools sort: -@ 1 -m 1G

## Results

| BWA threads | Runtime (s) | CPU (%) | Peak RAM (GiB) |
|---:|---:|---:|---:|
| 2 | 559.42 | 197 | 5.22 |
| 3 | 374.39 | 293 | 5.23 |
| 4 | 288.26 | 386 | 5.22 |
| 6 | 205.34 | 567 | 5.22 |
| 8 | 175.02 | 747 | 5.22 |

## Performance

- Baseline: 559.42 seconds (2 BWA threads).
- Best observed: 175.02 seconds (8 BWA threads).
- Speedup: approximately 3.20x.
- Runtime reduction: approximately 68.72%.

## Alignment validation

All five configurations produced identical flagstat counts:

- Total records: 2,012,495
- Primary records: 2,000,000
- Supplementary records: 12,495
- Primary mapped records: 1,992,876
- Primary mapping rate: approximately 99.64%
- Properly paired: 1,954,866
- Singletons: 3,258

All five BAM files passed samtools quickcheck and all alignment commands exited successfully.

## Interpretation and limitations

Peak resident memory remained approximately 5.22 GiB across configurations.

The 8-thread configuration achieved the lowest observed runtime. These are single-run measurements, so they are preliminary. Repeated trials are required to estimate variability and confirm the performance ranking.

The experiment uses a 1-million-read-pair subset, not the complete 10x dataset. Mapping statistics do not establish truth-set variant accuracy.

## Next research direction

Investigate read-chunk-level parallel alignment using synchronized paired-end chunks and compare concurrent execution against the single-process multithreaded baseline.
