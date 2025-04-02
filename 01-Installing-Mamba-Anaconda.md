Mamba is a fast, drop-in replacement for the Conda package manager, and it can be installed via the Miniforge installer, which provides a minimal conda environment. Follow these steps to install Mamba (or Anaconda if you prefer):

## Steps to Install Mamba/Anaconda

### 1. Download the Miniforge Installer

Use `wget` to download the Miniforge installer script for your system. This will automatically detect your OS and architecture (e.g., Linux, macOS, etc.):

```bash
wget "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
```

### 2. Run the Installer Script

Once the download is complete, run the installer script to install Miniforge, which includes the **Mamba** package manager by default (and **Conda** for compatibility):

```bash
bash Miniforge3-$(uname)-$(uname -m).sh
```

### 3. Follow the On-Screen Instructions

The installer will prompt you to review the license agreement and choose an installation location. You can usually accept the default options unless you need to customize the installation.

### 4. Initialize Conda/Mamba

Once the installation is complete, you may need to initialize the shell to set up Conda and Mamba:

```bash
source ~/miniforge3/bin/activate
```

To ensure Mamba (and Conda) is properly set up, restart your terminal or run:

```bash
conda init
```

This will configure the shell to automatically activate Conda/Mamba environments.

### 5. Verify the Installation

After installation, you can verify that **Mamba** (or **Conda**) is working by running:

```bash
mamba --version
```

Or for Conda:

```bash
conda --version
```

---

## Notes:

- **Mamba** is a faster alternative to Conda, but it uses the same environment and package repositories, so they are fully compatible.
- **Miniforge** is a lightweight version of Conda that includes the conda-forge channel, where the majority of community-supported packages are hosted.