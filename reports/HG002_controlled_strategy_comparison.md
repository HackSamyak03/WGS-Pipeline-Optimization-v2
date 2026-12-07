# HG002 Controlled Alignment Strategy Comparison

**Experiment date:** 7 December 2026
**Dataset:** HG002, 100,000 paired-end read pairs
**Read length:** 151 bp
**Reference:** GRCh38 primary assembly
**Aligner:** BWA-MEM 0.7.17
**Sorting:** SAMtools 1.19.2
**Splitting:** SeqKit 2.3.0

## 1. Objective

Compare three approaches to processing paired-end whole-genome
sequencing reads:

1. Single-process alignment using BWA4.
2. Sequential alignment of two FASTQ chunks using BWA4.
3. Concurrent alignment of two FASTQ chunks using BWA2 per process.

Measure execution time, CPU utilization, peak resident memory,
alignment statistics and merging overhead.

## 2. Experimental configurations

Common settings:
- BWA batch size: -K 10000000
- SAMtools sort: one thread
- SAMtools sort memory: 256 MB
- GRCh38 BWA index loaded through shared memory.
- Both chunk-based strategies use two chunks of 50,000 read pairs.

Strategy A — Single:
- One BWA process using four threads.
- One SAMtools sorting process.
- One complete output BAM.

Strategy B — Sequential:
- Two 50,000-pair chunks.
- Each chunk aligned using BWA four threads.
- Chunks processed one after another.
- Two sorted BAMs merged after alignment.

Strategy C — Concurrent:
- Two 50,000-pair chunks.
- Two simultaneous BWA processes, each using two threads.
- One SAMtools sorting thread per process.
- Two sorted BAMs merged after alignment.

## 3. Alignment and sorting runtime

| Trial | Single BWA4 | Sequential | Concurrent |
|---|---:|---:|---:|
| 1 | 65.59 | 31.47 | 30.26 |
| 2 | 27.20 | 27.10 | 28.91 |
| 3 | 26.44 | 27.00 | 28.12 |

All values are seconds.

## 4. Merge overhead

| Trial | Sequential merge | Concurrent merge |
|---|---:|---:|
| 1 | 0.74 | 0.72 |
| 2 | 0.74 | 0.72 |
| 3 | 0.73 | 0.74 |

All values are seconds. Single-process alignment does not require merging.

## 5. FASTQ splitting overhead

SeqKit split2 -p 2 was benchmarked separately.

- Wall-clock time: 0.22 seconds.
- Output: two chunks per mate.
- Reads per chunk: 50,000.
- Read length: 151 bp.
- Exit status: 0.

The four output FASTQ files were verified using SeqKit statistics.

The single-process pipeline does not require splitting.
For complete chunked-pipeline comparisons, the measured 0.22-second
splitting cost is added to each sequential and concurrent trial.
This is one splitting measurement, not three independent repetitions.

## 6. Complete pipeline runtime

Includes alignment, sorting, merging and splitting where applicable.

| Trial | Single BWA4 | Sequential | Concurrent |
|---|---:|---:|---:|
| 1 | 65.59 | 32.43 | 31.20 |
| 2 | 27.20 | 28.06 | 29.85 |
| 3 | 26.44 | 27.95 | 29.08 |
| Mean | 39.74 | 29.48 | 30.04 |
| Median | 27.20 | 28.06 | 29.85 |

All values are seconds.

## 7. Resource measurements

Average CPU utilization and average GNU time maximum RSS:

| Metric | Single | Sequential | Concurrent |
|---|---:|---:|---:|
| Average CPU utilization | 392.7% | 389.3% | 389.7% |
| Average maximum RSS | 5,380,620 KB | 5,241,147 KB | 5,240,355 KB |

GNU time maximum RSS is a process resource measurement.
It should not be interpreted as a measurement of aggregate,
system-wide memory consumption.

## 8. Alignment validation

All successful BAM outputs passed samtools quickcheck.

The chunked merged outputs showed:
- Primary alignment records: 200,000.
- Primary mapped records: 199,333.
- Primary mapping rate: approximately 99.67%.
- Properly paired records: 195,682.
- Properly paired rate: approximately 97.84%.
- Supplementary records: 1,212.

The single-process output showed:
- Primary alignment records: 200,000.
- Primary mapped records: 199,332.
- Primary mapping rate: approximately 99.67%.
- Properly paired records: 195,680.
- Properly paired rate: approximately 97.84%.
- Supplementary records: 1,214.

The summary statistics are very close but do not establish
record-level equivalence between the alignment approaches.

## 9. Findings

1. Single BWA4 achieved the lowest median complete-pipeline runtime
   at 27.20 seconds.

2. Sequential chunking achieved a median runtime of 28.06 seconds.

3. Concurrent chunking achieved a median runtime of 29.85 seconds.

4. Sequential and concurrent processing were relatively close
   in mean runtime, with a difference of approximately 1.9%.

5. Trial 1 of the single-process strategy took 65.59 seconds,
   much longer than its other two trials. This substantially
   affects its arithmetic mean.

6. Merge overhead was small for this 100,000-pair pilot,
   approximately 0.72–0.74 seconds per merge.

## 10. Limitations

- Only three successful trials were collected per strategy.
- The first concurrent Trial 1 attempt was interrupted and excluded;
  its successful retry was used as Trial 1.
- The single-process Trial 1 runtime was unusually high and is retained.
- FASTQ splitting was timed once.
- End-to-end measurements exclude reference indexing and
  shared-memory index staging.
- The experiment uses a 100,000-pair pilot, not a complete genome dataset.
- Chunking changes the pairing context available to BWA-MEM.
  Similar flagstat values do not prove identical alignments.
- Results may vary with host scheduling, thermal conditions,
  storage performance and system load.

## 11. Conclusion

For this 100,000-pair HG002 pilot, single-process BWA4 produced
the lowest median runtime. Sequential chunk processing was
close, while concurrent chunk processing did not demonstrate
a speed advantage.

The unusually slow first single-process trial creates substantial
runtime variability. Additional repetitions and larger datasets
are needed before drawing conclusions about general whole-genome
pipeline performance.

The results should therefore be treated as preliminary,
environment-specific experimental findings.
