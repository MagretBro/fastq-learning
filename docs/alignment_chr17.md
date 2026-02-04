
````markdown
# Alignment of Sequencing Reads to Human Chromosome 17 (HEK293T)

This is an educational project demonstrating the core steps of NGS data analysis: from preparing a reference genome to aligning short reads. Instead of working with the full genome to simplify the process and save computational resources, only chromosome 17 is used.

**Note:** This is a learning experiment, not a production-grade pipeline.

---

## Objective

To align short reads from the HEK293T cell line to a partial reference genome (chromosome 17) and analyze the results in order to understand:

* The process of aligning short reads to a reference sequence.
* The distribution of coverage along the chromosome.
* Challenges arising when analyzing a small genomic region instead of the whole genome.

---

## Data and Tools

### Reference Genome
* **Source:** [Ensembl FTP](https://ftp.ensembl.org/pub/release-*/fasta/homo_sapiens/dna/)
* **File:** `Homo_sapiens.GRCh38.dna.chromosome.17.fa`
* **Assembly:** GRCh38 (Genome Reference Consortium Human Build 38)
* **Indexing:** Performed using `bwa index` for subsequent alignment.

### Input Data (Sequencing Reads)
* **Source:** Merged sequencing data from HEK293T.
* **File:** `HEK293T_merged.fastq`
* **Parameters:** Paired-end Illumina reads, length 151 bp.

### Software
* **BWA** (version X.X.X) - for alignment
* **Samtools** (version X.X.X) - for SAM/BAM processing
* **FastQC / MultiQC** - for quality control  

---

## Methodology

### 1. Reference Genome Preparation

Only chromosome 17 was downloaded and indexed.

```bash
# Example: download chromosome 17
# wget ftp://.../Homo_sapiens.GRCh38.dna.chromosome.17.fa.gz
# gunzip Homo_sapiens.GRCh38.dna.chromosome.17.fa.gz

# Indexing for BWA alignment
bwa index Homo_sapiens.GRCh38.dna.chromosome.17.fa
````

---

### 2. Read Alignment

Reads were aligned using the BWA-MEM algorithm:

```bash
bwa mem ref/Homo_sapiens.GRCh38.dna.chromosome.17.fa \
       raw/HEK293T_merged.fastq \
       > results/aln_chr17.sam
```

**Explanation:**

* `bwa mem` - aligns short reads to the reference sequence.
* `ref/Homo_sapiens.GRCh38.dna.chromosome.17.fa` - reference genome (chr17).
* `raw/HEK293T_merged.fastq` - merged FASTQ reads from HEK293T.
* `> results/aln_chr17.sam` - output SAM file.

---

### 3. Post-processing

If SAM to BAM conversion and coverage calculation were performed:

```bash
# Convert SAM to BAM
samtools view -Sb results/aln_chr17.sam > results/aln_chr17.bam

# Sort BAM
samtools sort results/aln_chr17.bam -o results/aln_chr17.sorted.bam

# Index BAM
samtools index results/aln_chr17.sorted.bam

# Calculate coverage
samtools depth results/aln_chr17.sorted.bam > results/chr17.depth
```

**Notes:**

* Sorting and indexing are necessary for downstream analysis.
* Coverage file (`chr17.depth`) can be used to plot coverage distribution.

---

## Results and Observations

* Primary output: `aln_chr17.sam` / `aln_chr17.sorted.bam`
* Coverage distribution along chromosome 17 (plot can be added as screenshot).
* Challenges observed:

  * Reads mapping only to chromosome 17; others have no match.
  * Potential low-quality or ambiguous alignments.
  * Learning observation: analyzing only a small chromosome may miss genomic context.

---

## Visualization

Add **screenshots of QC and coverage plots** here:

* FastQC of merged reads: `HEK293T_merged_fastqc.html`
* Trimmed reads QC: `HEK293T_merged_trimmed_fastqc.html`
* MultiQC summary: `multiqc_report.html`

**Tip:** Place screenshots in the `docs/images/` folder and reference them in Markdown:

```markdown
![FastQC of merged reads](images/HEK293T_merged_fastqc.png)
![MultiQC summary](images/multiqc_report.png)
```

---

## Conclusion

This experiment demonstrates:

* How to align short reads to a partial reference genome.
* How to perform basic QC and coverage analysis.
* The limitations of using only a single chromosome instead of the whole genome.

*To reproduce this analysis, the `HEK293T_merged.fastq` data and reference chromosome 17 file are required.*

