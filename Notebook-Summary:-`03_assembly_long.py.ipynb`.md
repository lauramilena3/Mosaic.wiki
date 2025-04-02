
# 🧬 

This notebook is part of the **MOSAIC** viral metagenomics pipeline and focuses on the assembly of **long-read (Nanopore)** sequencing data. It leverages long-read assemblers and post-processing tools to produce high-quality viral genome assemblies.

---

## 📥 Inputs

| Input | Description |
|-------|-------------|
| `*.fastq.gz` or `.fastq` | Quality-controlled Nanopore reads for each sample |
| `config.yaml` | User-defined parameters including assembler choice and thresholds |
| `long_reads/` directory | Folder containing processed long-read datasets |
| Optional: Reference contigs | For benchmarking or hybrid comparison |

---

## 🧪 Tools and Methods

- **Flye** or **Canu**: Used for de novo long-read assembly (user-defined)
- **Racon** and **Medaka**: Polishing tools to improve assembly accuracy
- **QUAST**: Provides assembly statistics and quality metrics
- **BBMap** / **samtools**: For read mapping and coverage calculation

---

## 📤 Outputs

| Output | Description |
|--------|-------------|
| `assembly.fasta` | Assembled contigs from long-read data |
| `polished_assembly.fasta` | Polished contigs post-error correction |
| `coverage_stats.tsv` | Per-contig depth and mapping statistics |
| `quast_report/` | Quality reports including contig length, N50, GC content, etc. |
| `filtered_assembly.fasta` | Contigs filtered by length, coverage, and quality |

---

## ⚙️ Features

- Supports **Flye** and **Canu** for flexibility in assembly strategies
- Applies **multi-step polishing** to improve raw assembly accuracy
- Filters contigs by size and coverage for high-confidence viral genome recovery
- Evaluates assembly quality with standard metrics

---

## 🧠 Purpose

This notebook enables:

- Viral genome assembly using long-read sequencing (Nanopore)
- Improvement of assembly accuracy through polishing
- Quality assessment and filtering for downstream analysis

---

## 📌 Next Step

After completing this step, proceed to:
- **Hybrid assembly merging (if applicable)**
- **vOTU clustering**
- **Annotation (e.g., DRAM, VIBRANT)**
