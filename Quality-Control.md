

## 🔬 Quality Control Workflow

The QC process includes the following steps:

1. Pre-cleaning quality assessment  
2. Adapter and low-quality base removal  
3. Eukaryotic contamination removal  
4. ΦX174 and user contaminant removal  
5. Post-cleaning quality assessment  
6. Read subsampling  
7. Read normalization

---

### 🧪 Tools Used in QC

- **FastQC** (Illumina)
- **nanoQC** (Nanopore)
- **MultiQC**: Aggregated quality reports
- **Trimmomatic**: Adapter & quality trimming (Illumina)
- **Porechop** and **NanoFilt**: Adapter & quality trimming (Nanopore)
- **Kraken2**: Taxonomic classification
- **BBduk**, **BBNorm**, **Bbcountunique** (BBtools suite)

---

## 📊 Key Figures

### **Figure 1: Mean Quality Scores**

Mean sequence quality scores of 88 phyllosphere viromes:
- **Top**: Pre-trimming — scores mostly above Q20  
- **Bottom**: Post-trimming — scores improved to Q28+

### **Figure 2: Adapter Content**

MultiQC adapter content analysis:
- **Top**: High adapter presence before trimming  
- **Bottom**: Adapter content reduced below 5% after trimming

### **Figure 3: Nanopore Read Quality**

- **Top**: Low quality at both read ends (common in Nanopore)  
- **Bottom**: Improved scores post-trimming with NanoFilt

### **Figure 4: Nucleotide Frequency**

- **Top**: Uneven base frequency pre-trimming, suggesting adapter contamination  
- **Bottom**: Uniform distribution post-trimming  
- Consistent GC content (~44%)

---

## 🧬 Taxonomic Classification

### **Figure 5: OW Sample Classification (Family-Level)**

- High proportion of **unclassified reads** — expected in viral metagenomes  
- Known phage families like **Siphoviridae** (green) detected  
- Some reads assigned to **Pseudomonadaceae** and **Lactobacillaceae**

### **Figure 6: Phyllosphere Viromes (Genus-Level)**

- Contamination by **Triticum aestivum** (wheat DNA) in 2021 samples  
- High proportion of **Hamiltonella**-assigned reads — associated with **APSE prophages**  
- Unclassified reads dominate, consistent with viral dark matter

---

## 📈 Sequencing Depth & K-mer Diversity

### **Figure 7: Rarefaction Curve**

- Shows % known k-mers vs. number of reads  
- Logarithmic fit used to estimate **optimal sequencing depth**  
- For example:
  - **Vir_3_0**: Needs ~12M reads (had 9.5M)  
  - **Vir_3_2**: Adequate depth reached

---

## 🔁 Read Normalization

### **Figure 8: K-mer Depth Distribution**

- **Left**: Pre-normalization — wide variability in depth  
- **Right**: Post-normalization — peak near **100x**, ideal for assembly  
- Reduces memory and speeds up assembly

---

## 📉 Summary of Removed Reads

### **Figure 9: Read Filtering Stats**

- **Top**: Number of reads removed at each QC step  
- **Bottom**: Percentage of reads removed  
- High number of reads removed during normalization (>100x coverage), indicating dominance of specific phages

---

## 📌 Notes

- Viral dark matter leads to high % of unclassified reads  
- Read normalization helps manage resource usage during assembly  
- Host and bacterial contamination, including prophage DNA, may require downstream filtering

---

🧠 **Next Step**: Proceed to [Assembly and Annotation](#)  
📎 For more info on the tools, visit: [BBTools](https://jgi.doe.gov/data-and-tools/bbtools/)
