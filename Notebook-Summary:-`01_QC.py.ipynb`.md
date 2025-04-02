


This notebook is part of the **MOSAIC** viral metagenomics pipeline. It processes, summarizes, and visualizes results from the quality control (QC) stage. The goal is to provide an intuitive and thorough summary of sample quality, contamination levels, taxonomic classification, and sequencing depth.

---

## 📥 Inputs

| Input | Description |
|-------|-------------|
| `*.txt` summary files | Reports from trimming, filtering, normalization, and classification steps |
| `MultiQC` reports | Aggregated statistics including quality scores, adapter content, GC content |
| `kraken_report.tsv` | Taxonomic classification results at genus/family level |
| `kmer_stats.txt` | Rarefaction analysis of k-mer diversity vs. sequencing depth |
| `bbnorm.hist` | Histogram of k-mer depth, used for digital normalization visualization |
| Sample names (e.g., `Vir_3_0`) | Used to group and label samples |

---

## 📤 Outputs

| Output | Description |
|--------|-------------|
| `QC_summary_plots.png` / `.pdf` | Multi-panel visual summaries of read quality, GC content, adapters |
| `Kraken_barplots.png` | Taxonomic classification bar plots (family/genus level) |
| `Rarefaction_curves.png` | Rarefaction curve: % known k-mers vs. sequencing depth |
| `Normalization_histograms.png` | K-mer depth histograms (before/after normalization) |
| `Removed_reads_summary.csv` | Tabular summary of read removal at each QC step |
| `Taxonomic_summary.csv` | Aggregated Kraken results by taxonomic category |

---

## 🧬 Purpose

The notebook consolidates outputs from various tools to help you:

- Validate trimming and adapter removal
- Check for eukaryotic and other contaminants
- Assess sequencing depth adequacy
- Review normalization efficiency
- Visualize taxonomy of viral reads

---

## 🧠 Next Step

After reviewing this notebook’s outputs, you can proceed to:
- **Assembly**
- **vOTU clustering**
- **Annotation**

