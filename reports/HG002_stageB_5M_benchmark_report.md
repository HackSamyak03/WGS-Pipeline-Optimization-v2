# HG002 Stage B: 5M Paired-Read Benchmark Comparison

**Experiment period:** 8–10 December 2026
**Dataset:** HG002 HiSeq X PCR-free, 30× source; 5,000,000 paired-end reads
**Read length:** 150 bp per mate
**Reference:** GRCh38 primary assembly (Ensembl release 113)
**Aligner:** BWA-MEM 0.7.17-r1188
**Sorter:** SAMtools 1.19.2
**FASTQ utility:** SeqKit 2.3.0

## 1. Objective

Compare single-process, sequential chunked and concurrent chunked BWA-MEM processing on the same 5-million-pair HG002 dataset. Measure alignment and sorting time, merge overhead, preprocessing overhead, CPU use, maximum resident set size and aggregate alignment statistics.

## 2. Dataset provenance and preparation

- Source: public Google Cloud Storage bucket `brain-genomics-public`.
- Source objects: HG002 HiSeq X PCR-free 30× paired FASTQ files.
- The first 10,000,000 records from each mate were streamed from the compressed source and retained as a local paired dataset.
- The 10M R1 and R2 files each contain 10,000,000 reads of 150 bp.
- All 10,000,000 R1/R2 identifiers were checked for matching order.
- The 5M dataset consists of the first 5,000,000 pairs of that verified 10M subset.
- Both 5M FASTQ files passed GZIP integrity checks and all 5,000,000 read-pair identifiers were independently verified.
- The 5M paired dataset is approximately 927 MB compressed in total.

**Sampling limitation:** These are deterministic prefixes of the source FASTQ files, not randomly sampled reads. The 5M set is nested within the 10M set. Results describe this selected subset and should not be treated as a random sample of all HG002 reads.

## 3. Computing environment

- Laptop: Samsung Galaxy Book, Intel Core Ultra 7 255U, 16 GB host RAM.
- Runtime environment: Ubuntu 24.04.5 under WSL2.
- WSL-visible resources: 14 vCPUs, approximately 7.5 GiB RAM, 2 GiB swap.
- Reference index: BWA index for GRCh38 primary assembly.
- The BWA index was staged in `/dev/shm` and both processes in concurrent runs logged shared-memory index attachment.

## 4. Experimental configurations

**Strategy A — Single BWA4**
- One BWA-MEM process using four threads on all 5M pairs.
- SAMtools sort using one thread and `-m 256M`.
- One final coordinate-sorted BAM; no merge required.

**Strategy B — Sequential BWA4**
- `seqkit split2 -p 2` produced two chunks of 2.5M pairs each.
- Each chunk was aligned with BWA four threads and sorted with one SAMtools thread (`-m 256M`).
- The two chunk jobs ran sequentially; their coordinate-sorted BAMs were merged after alignment.

**Strategy C — Concurrent BWA2 × 2**
- The same two 2.5M-pair chunks were used.
- Two BWA-MEM processes ran simultaneously, each using two threads.
- Each process used one SAMtools sorting thread (`-m 256M`).
- The two coordinate-sorted BAMs were merged after alignment.

All BWA runs used `-K 10000000` and the same GRCh38 reference/index. The chunk files were created once and reused across the three repetitions of each chunked strategy.

## 5. Raw trial measurements

Times are wall-clock seconds. `Alignment + sort` is the measured BWA-to-SAMtools pipeline time. Merge time is measured separately. The split overhead is the single measured SeqKit split operation.

| Strategy | Trial | Alignment + sort | Merge | Split overhead added | Complete pipeline |
|---|---:|---:|---:|---:|---:|
| Single BWA4 | 1 | 25:27.28 | — | — | 25:27.28 |
| Single BWA4 | 2 | 24:18.60 | — | — | 24:18.60 |
| Single BWA4 | 3 | 24:36.07 | — | — | 24:36.07 |
| Sequential BWA4 | 1 | 24:12.37 | 0:55.57 | 0:11.40 | 25:19.34 |
| Sequential BWA4 | 2 | 23:31.05 | 0:54.09 | 0:11.40 | 24:36.54 |
| Sequential BWA4 | 3 | 25:59.97 | 0:51.60 | 0:11.40 | 27:02.97 |
| Concurrent BWA2x2 | 1 | 25:52.89 | 0:45.30 | 0:11.40 | 26:49.59 |
| Concurrent BWA2x2 | 2 | 25:13.13 | 0:45.35 | 0:11.40 | 26:09.88 |
| Concurrent BWA2x2 | 3 | 25:05.36 | 0:48.51 | 0:11.40 | 26:05.27 |

**Split-time qualification:** SeqKit splitting took 11.40 seconds in one measured run. This value is added once to each chunked strategy's complete-pipeline scenario for comparison. It was not independently repeated three times. The directly measured alignment-plus-merge times are also reported separately.

## 6. Summary statistics

Statistics below use the complete-pipeline times, including the 11.40-second splitting allowance for chunked strategies. Standard deviation is the sample standard deviation (`n-1`).

| Strategy | Mean | Median | Sample SD | CV |
|---|---:|---:|---:|---:|
| Single BWA4 | 24:47.32 | 24:36.07 | 35.69 s | 2.40% |
| Sequential BWA4 | 25:39.62 | 25:19.34 | 75.29 s | 4.89% |
| Concurrent BWA2x2 | 26:21.58 | 26:09.88 | 24.37 s | 1.54% |

## 7. Resource measurements

| Strategy | Trial | CPU utilization | GNU time max RSS (KB) |
|---|---:|---:|---:|
| Single BWA4 | 1 | 389% | 5,527,148 |
| Single BWA4 | 2 | 387% | 5,527,796 |
| Single BWA4 | 3 | 391% | 5,527,024 |
| Sequential BWA4 | 1 | 391% | 5,520,564 |
| Sequential BWA4 | 2 | 390% | 5,520,468 |
| Sequential BWA4 | 3 | 391% | 5,520,824 |
| Concurrent BWA2x2 | 1 | 401% | 5,518,620 |
| Concurrent BWA2x2 | 2 | 399% | 5,517,972 |
| Concurrent BWA2x2 | 3 | 398% | 5,518,976 |

Merge-resource measurements:

| Strategy | Trial | Merge wall time | Merge CPU | Merge max RSS (KB) |
|---|---:|---:|---:|---:|
| Sequential BWA4 | 1 | 0:55.57 | 112% | 10,940 |
| Sequential BWA4 | 2 | 0:54.09 | 112% | 11,012 |
| Sequential BWA4 | 3 | 0:51.60 | 111% | 11,024 |
| Concurrent BWA2x2 | 1 | 0:45.30 | 117% | 10,952 |
| Concurrent BWA2x2 | 2 | 0:45.35 | 118% | 10,964 |
| Concurrent BWA2x2 | 3 | 0:48.51 | 117% | 10,992 |

**Memory interpretation:** GNU `time` maximum RSS is the process/resource measurement recorded for the timed command. It is not a system-wide memory trace and must not be interpreted as the aggregate simultaneous RAM use of both concurrent pipelines. Concurrent memory comparisons should be complemented by system-wide monitoring in future experiments.

## 8. Alignment validation and quality indicators

All nine final BAM outputs passed `samtools quickcheck`. Both chunk processes in every sequential and concurrent trial logged that the BWA index was loaded from shared memory.

| Metric | Single BWA4 | Sequential merged | Concurrent merged |
|---|---:|---:|---:|
| Primary records | 10,000,000 | 10,000,000 | 10,000,000 |
| Primary mapped | 9,915,913 | 9,915,908 | 9,915,908 |
| Primary mapping rate | 99.15913% | 99.15908% | 99.15908% |
| Properly paired | 9,664,744 | 9,664,678 | 9,664,678 |
| Properly paired rate | 96.64744% | 96.64678% | 96.64678% |
| Supplementary records | 59,704 | 59,724 | 59,724 |

The chunked strategies have matching aggregate flagstat counts. Single and chunked processing differ slightly in primary mapped, properly paired and supplementary record counts. Similar aggregate statistics do not demonstrate record-level equivalence. A read-level alignment comparison and investigation of BWA pairing/insert-size estimation across chunks remain future validation tasks.

These metrics are alignment summaries, not a truth-set assessment of variant accuracy or biological correctness.

## 9. Findings

- Single BWA4 has the lowest median complete-pipeline runtime (24:36.07).
- Sequential BWA4 has a median complete-pipeline runtime of 25:19.34, 43.27 seconds (2.93%) slower than Single BWA4.
- Concurrent BWA2 × 2 has a median complete-pipeline runtime of 26:09.88, 93.81 seconds (6.36%) slower than Single BWA4.
- Concurrent processing showed the lowest observed run-to-run variation among the three strategies, but did not achieve the fastest median runtime.
- Sequential and concurrent chunk merging each took approximately 45–56 seconds.
- FASTQ splitting was inexpensive for this 5M dataset (11.40 seconds), but it is included only as a single measured preprocessing allowance.

## 10. Limitations and interpretation

1. Only three successful repetitions were run per strategy; variability estimates are preliminary.
2. FASTQ splitting was measured once, not three times. Its measured cost was added to chunked complete-pipeline calculations as a scenario estimate.
3. Reference indexing and shared-memory staging were performed before benchmarking and are excluded from all runtimes.
4. The dataset is a deterministic prefix of the source FASTQs, not a random sample.
5. Chunking can change BWA-MEM's batch/pair-context behavior. Aggregate mapping metrics are close but not identical to the single-process output.
6. No record-level equivalence test, truth-set variant evaluation or downstream variant-calling comparison is included in this Stage B benchmark.
7. GNU time maximum RSS does not replace aggregate system-wide memory monitoring for concurrent runs.
8. Results are specific to this laptop, WSL resource allocation, software versions and experimental conditions.

## 11. Conclusion

On this 5-million-pair HG002 subset, single-process BWA4 achieved the lowest median complete-pipeline time. Sequential chunking was modestly slower after accounting for merging and the measured split allowance. Concurrent chunking was slower than both alternatives in median runtime, although it displayed the smallest observed timing variation.

These results support using single-process BWA4 as the current performance baseline for the 10M experiment. They do not establish universal superiority. Larger-scale testing, more repetitions, system-wide memory monitoring and record-level alignment validation are required before stronger conclusions.

## 12. Reproducibility artifacts

- Raw Stage B timing, BWA and SAMtools logs: `logs/stageB/`.
- Dataset streaming/extraction logs: `logs/HG002_stageB_*.time` and `logs/HG002_stageB_*_curl.log`.
- Trial-level result table: `benchmarks/alignment/HG002_stageB_5M_strategy_comparison.csv`.
- This report: `reports/HG002_stageB_5M_benchmark_report.md`.
- FASTQ and BAM data are intentionally excluded from Git.
