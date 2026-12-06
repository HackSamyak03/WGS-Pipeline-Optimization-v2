# HG002 Parallel Alignment — Pilot Experiment 06

## Dataset

- HG002 paired-end pilot dataset
- 100,000 read pairs
- 151 bp per mate
- Reference: Ensembl GRCh38 primary assembly, release 113
- BWA: 0.7.17
- SAMtools: 1.19.2

## FASTQ integrity

- Two paired-end chunks, each containing 50,000 pairs
- R1/R2 pairing verified in both chunks
- All original R1 records preserved
- All original R2 records preserved
- Sequence and quality comparisons passed after reverse-strand normalization

## Performance results

| Strategy | Runtime (s) | CPU (%) | Reported peak RSS (KB) |
|---|---:|---:|---:|
| Single BWA4 | 32.39 | 348 | 5453104 |
| Sequential chunks, BWA4 | 37.91 | 298 | 5428404 |
| Concurrent chunks, BWA2 x 2 | 34.59 | 356 | 5240076 |

These are single-run exploratory measurements. The configurations differed in reference-index loading mode and SAMtools sorting memory. The GNU time maximum RSS for concurrent jobs is not the aggregate peak memory of both processes. These runtimes must not be treated as a controlled performance ranking.

## Shared reference

The BWA reference index was successfully staged in shared memory.

- Index size: 5,424,602,548 bytes
- Both concurrent BWA processes reported attaching to the shared index.
- Concurrent alignment completed successfully.

## BAM validation

- Both concurrent BAM files passed samtools quickcheck.
- The merged BAM passed samtools quickcheck.
- The merged BAM was coordinate sorted.
- Total records: 201,212
- Primary records: 200,000
- Supplementary records: 1,212
- Primary mapped: 199,333
- Properly paired alignment records: 195,682

## Alignment consistency

Sequential and concurrent chunk alignment produced identical records across the first 11 SAM fields after sorting the records.

Compared with the single-process alignment:

- All 200,000 primary read-mate identifiers were present in both BAM files.
- 6,751 primary alignment records differed in genomic location.
- These involved 3,579 unique read IDs.
- 6,646 of the location-changed records had MAPQ 0 in both workflows.
- Sequence and quality differences were zero after reverse-strand normalization.
- 96 of 100,000 read pairs changed their broad pairing classification.

The comparison did not establish byte-for-byte BAM identity. Optional SAM tags and BAM headers were not included in the 11-field equality check.

## Pair classification

| Category | Single | Concurrent |
|---|---:|---:|
| Same chromosome, properly paired | 97,840 | 97,841 |
| Cross chromosome | 1,224 | 1,225 |
| Same chromosome, not proper | 447 | 446 |
| One unmapped | 310 | 309 |
| Both unmapped | 179 | 179 |

## Interpretation

The original read data was preserved. Chunk-based alignment changed some primary alignment decisions, mostly involving low-MAPQ records.

Sequential and concurrent processing of the same chunks produced identical core SAM records. This suggests that the observed alignment differences are associated with chunk partitioning rather than concurrent scheduling alone.

This explanation remains a hypothesis and should be investigated further.

## Limitations and next steps

- Only one timing trial was performed per strategy.
- Reference-index loading modes differed between runs.
- Sorting memory settings differed.
- Aggregate concurrent memory usage was not independently measured.
- No truth-set variant accuracy evaluation was performed.

Next: conduct controlled repeated benchmarks using identical reference-loading, sorting and resource configurations. Evaluate BWA-MEM2 and chromosome-level parallel variant calling separately.
