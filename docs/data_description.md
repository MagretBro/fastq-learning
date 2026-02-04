# HEK293T Sequencing Data Description

This document summarizes the raw and processed sequencing data used in the FASTQ learning project.

---

## Raw Data

All raw sequencing files are stored locally in the `data/raw/` folder. They are **not tracked by Git** due to their size.

### Files

| File name | Type | Notes |
|-----------|------|-------|
| `SRR34339883.fastq` | FASTQ | Paired-end Illumina reads, 151 bp |
| `SRR34339884.fastq` | FASTQ | Paired-end Illumina reads, 151 bp |
| `SRR34339885.fastq` | FASTQ | Paired-end Illumina reads, 151 bp |
| `HEK293T_merged.fastq` | FASTQ | Merged reads from all samples |
| `HEK293T_merged_trimmed.fastq` | FASTQ | Reads after adapter trimming |
| `HEK293T_amplicon.fastq` | FASTQ | Subset of reads for a specific amplicon (chr17 region) |
| `HEK293T_hotspot.fastq` | FASTQ | Subset of reads for high-coverage hotspot region (chr17) |

---

## Processed Data

Processed data are in `data/qc/` and `data/ref/`:

- **QC results** (`data/qc/`):
  * FastQC HTML and ZIP reports for raw and trimmed reads
  * MultiQC summary report (`multiqc_report.html`)  
  * PNG images for visualization stored in `docs/images/`

- **Reference genome** (`data/ref/`):
  * `Homo_sapiens.GRCh38.dna.chromosome.17.fa` - chromosome 17 reference
  * Indexed files for alignment (`.bwt`, `.pac`, `.ann`, `.amb`, `.sa`)

- **Alignment results** (`data/`):
  * `aln_chr17.sam` - raw SAM file
  * `aln_chr17.bam` - BAM conversion
  * `aln_chr17.sorted.bam` - sorted BAM
  * `aln_chr17.sorted.bam.bai` - BAM index
  * `chr17.depth` - coverage information
  * `aln_chr17_amplicon.bam` - BAM for amplicon subset
  * `chr17_hotspot.bam` - BAM for hotspot subset

---

## Notes

* The raw FASTQ files are **large**; only store them locally.
* QC images and summaries are included to allow easy inspection without opening the raw FASTQ.
* Alignment files are stored in `data/` for reference; small subsets can be shared for teaching purposes.

---

**This document serves as a reference for all input and intermediate files used in the alignment experiment.**
