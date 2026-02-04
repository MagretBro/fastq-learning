# FASTQ learning project (HEK293T)

This repository contains a **learning and exploration project** focused on
understanding NGS (Next Generation Sequencing) data processing using
human HEK293T sequencing data.

The goal of this project is not to build a production-ready pipeline,
but to **gain hands-on understanding of each analysis step** and to
document observations and conclusions.

---

## Project goals

- Understand FASTQ file structure and sequencing reads
- Perform and interpret quality control (FastQC, MultiQC)
- Experiment with read alignment to a reference genome
- Explore coverage, depth, and alignment artifacts
- Practice documenting bioinformatics analyses in a reproducible way

---

## Project structure

```text
fastq-learning/
├── README.md
├── .gitignore
├── docker/
│   └── Dockerfile
├── docker-compose.yml
├── docs/
│   ├── data_description.md
│   ├── qc_summary.md
│   └── alignment_chr17.md
└── data/        # local only, not tracked by git
