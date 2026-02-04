# Quality control summary (HEK293T)

## Input data
QC analysis was performed on merged HEK293T FASTQ reads before and after trimming.

- Raw merged reads: `HEK293T_merged.fastq`
- Trimmed reads: `HEK293T_merged_trimmed.fastq`
- QC tools: FastQC, MultiQC

---

## General statistics

![General statistics](images/qc/multiqc_general_stats.png)

The merged dataset contains approximately **5.2 million reads** with a fixed read length of **151 bp**.
After trimming, the number of reads decreased to **~3.9 million**, with read lengths ranging from **141-151 bp**.

The GC content remained stable at approximately **45%**, indicating no major GC bias introduced during trimming.

---

## Sequence quality

![Sequence quality histograms](images/qc/multiqc_sequence_quality_histograms.png)

Sequence quality histograms show that the majority of reads have high Phred quality scores,
with a clear peak above **Q30**, indicating good overall sequencing quality.

No significant low-quality tail is observed, suggesting that the sequencing run was technically successful.

---

## Warnings and failed modules

Several FastQC modules failed both before and after trimming:

- **Per base sequence content**
- **Per sequence GC content**
- **Sequence duplication levels**
- **Overrepresented sequences**

These failures are expected for transcriptomic or amplicon-like data and are likely caused by:
- non-random sequence composition
- PCR amplification bias
- presence of highly expressed or repetitive sequences

Trimming reduced the total number of reads but did not eliminate duplication or GC-related warnings,
suggesting that these issues originate from library composition rather than sequencing artifacts.

---

## Conclusion

Overall, the sequencing data show **high base quality** and are suitable for downstream analysis.
QC warnings are consistent with the biological and experimental nature of the dataset and
do not indicate technical failure.
