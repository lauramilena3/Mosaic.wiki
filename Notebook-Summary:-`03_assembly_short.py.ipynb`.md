
# 🧬

This notebook is part of the **MOSAIC** viral metagenomics pipeline. It handles the assembly of **short-read (Illumina)** metagenomic data using various tools and strategies, including subassembly, filtering, and quality assessment of assembled contigs.

---

## 📥 Inputs

| Input | Description |
|-------|-------------|
| `*.fastq.gz` files | Quality-controlled Illumina paired-end reads |
| `config.yaml` | Parameters including subassembly options, minimum contig length, etc. |
| `assembly/` directory | Contains previous results or is created to store new assemblies |
| Optional: Reference contigs | Used for vOTU clustering or benchmarking |
| Sample names | Used for individual assemblies and subassemblies |

---

## 🧪 Tools and Methods

- **metaSPAdes**: Main assembler used for short-read viral metagenomes
- **subassembly**: Optional step assembling subsets (e.g., 10%, 20%...) to recover rare viruses
- **BBMap**, **samtools**: Used to calculate mapping statistics
- **QUAST**: Evaluates contig quality and assembly metrics

---

## 📤 Outputs

| Output | Description |
|--------|-------------|
| `contigs.fasta` | Main assembly output per sample (or subassembly iteration) |
| `assembly_stats.tsv` | Summary statistics (e.g., N50, total contigs, longest contig, GC%) |
| `coverage_stats.tsv` | Mapping-based coverage estimates |
| `filtered_contigs.fasta` | Contigs passing length and quality thresholds |
| `quast_report/` | HTML and TSV reports evaluating assembly quality |

---

## ⚙️ Features

- Supports **subassembly strategy**: assembles smaller subsets of reads to improve recovery of rare/low-abundance viral genomes
- Includes **post-assembly filtering** based on:
  - Contig length (e.g., >1kb or >10kb)
  - Coverage
  - Redundancy or known contamination
- Provides comprehensive **assembly statistics** and quality checks

---

## 🧠 Purpose

This notebook aims to:

- Assemble viral genomes from short-read datasets
- Improve recovery using subassembly techniques
- Evaluate and summarize the quality of assembled contigs
- Prepare high-confidence contigs for downstream vOTU clustering and annotation

---

## 📌 Next Step

Proceed to:
- **Long-read assembly** (if using Nanopore)
- **vOTU clustering**
- **DRAM or VIBRANT annotations**
