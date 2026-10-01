
# 🧬 Step 02: Running the MOSAIC Viral Metagenomics Workflow

This guide will walk you through how to execute the **viral metagenomics analysis** using the MOSAIC pipeline. It assumes you've already set up your environment and organized your raw data correctly.

The pipeline can handle:
- (a) Illumina Paired-End (PE) data only
- (b) A combination of Illumina PE and Nanopore data

---

## 📁 Input Data Format

Ensure your raw FASTQ files are stored in the `00_RAW_DATA/` directory.

### File Naming Conventions:
- **Illumina:**
  - `<Sample_Name>_R1.fastq.gz`
  - `<Sample_Name>_R2.fastq.gz`
- **Nanopore:**
  - `<Sample_Name>_nanopore.fastq.gz`

### Example Directory Structure:
```
00_RAW_DATA/
├── sample1_R1.fastq.gz
├── sample1_R2.fastq.gz
├── sample2_R1.fastq.gz
├── sample2_R2.fastq.gz
├── sample2_nanopore.fastq.gz
```

---

## ⚙️ Environment Setup

Activate the Conda environment and navigate to the MOSAIC directory:

```bash
conda activate Mosaic_workflow
conda config --env --set channel_priority flexible
cd ~/apps/MOSAIC/mosaic
```

Set flexible channel priority after activating `Mosaic_workflow`. Some rule
environments, such as VIGA, need dependencies from lower-priority channels.
The `--env` option saves this setting inside `Mosaic_workflow`, leaving your
user-wide Conda configuration unchanged. It applies while this environment is
active, including when Snakemake creates its rule environments.

Check the active setting with:

```bash
conda config --show channel_priority
```

The output should be `channel_priority: flexible`.

---

## 🚀 Run the Workflow

Customize and run the pipeline by setting key parameters.

### Key Parameters:
- `input_dir`: Path to the `00_RAW_DATA/` directory
- `threads`: Number of threads (e.g., 32–144)
- `ecc_memory`: Memory for read normalization (MB)
- `subassembly`: Enable subassembly stages
- `additional_reference_contigs`: Path to known reference contigs
- `assembly_stats`: Enable assembly stats module
- `subsampling`: Normalize read counts across samples
- `min_votu_length`: Minimum vOTU length (e.g., 10000)
- `run_vcontact`: Run vContact2 clustering
- `imgvr_blast`: Enable IMG/VR v3 BLAST step
- `run_DRAM`: Run DRAM functional annotation
- `microbial_spacers`: Path to predicted CRISPR spacers
- `long_assembler`: (Optional) Choose `flye` or `canu` for Nanopore

---

## 🧪 Dry-Run (Test Run)

Before executing the full workflow, use a **dry-run** to check the plan:

```bash
snakemake --use-conda --config \
  input_dir=/home/lmf/MOSAIC/ORGANIC/00_RAW_DATA/ \
  subassembly=True \
  assembly_stats=True \
  additional_reference_contigs=/home/lmf/MOSAIC/ORGANIC/Jacob_5_phages.tot.fasta \
  subsampling=True \
  min_votu_length=10000 \
  run_vcontact=True \
  imgvr_blast=True \
  run_DRAM=True \
  microbial_spacers=/home/lmf/MOSAIC/ORGANIC/minced_predicted_spacers.fa \
  --j 144 -k -n
```

> - `-n`: Dry-run mode (no commands are executed)
> - `-j`: Number of threads
> - `-k`: Continue execution even if some jobs fail

---


## 🔍 Check Dry-Run Output

- ✅ Sample detection (especially for Nanopore)

The output should list all the samples you intend to analyze, like this:
![image](https://github.com/user-attachments/assets/bd27e5e0-c751-4d86-86b3-141643e7a9fc)

- 🧱 Summary of workflow steps

The dry-run will also display a summary of the steps that will be executed. Review these steps to confirm that everything looks correct.
![image](https://github.com/user-attachments/assets/c7f492ad-5cf3-4e79-95a7-2d016af158e5)

- 📊 Optional: Generate a workflow graph

```bash
snakemake --use-conda --config ... -k -n --rulegraph \
  | sed -n '/digraph/,$p' | dot -Tpng > wiki_dag.png
```
This command generates a PNG that visualizes the rule order in your workflow, providing a clear and organized representation of the steps and their dependencies.
![image](https://github.com/user-attachments/assets/9cae7f69-182d-4d27-9417-4527ec35c510)

---

## ✅ Run the Real Workflow

Once you're confident the setup is correct, **remove `-n`** to execute:

```bash
snakemake --use-conda --config \
  input_dir=/home/lmf/MOSAIC/ORGANIC/00_RAW_DATA/ \
  subassembly=True \
  assembly_stats=True \
  additional_reference_contigs=/home/lmf/MOSAIC/ORGANIC/Jacob_5_phages.tot.fasta \
  subsampling=True \
  min_votu_length=10000 \
  run_vcontact=True \
  imgvr_blast=True \
  run_DRAM=True \
  microbial_spacers=/home/lmf/MOSAIC/ORGANIC/minced_predicted_spacers.fa \
  --j 144 -k
```

This will kick off the full viral assembly and annotation workflow.

---

**Next Step:** Monitor outputs and inspect log files to confirm successful completion of each rule.
