# Environment Setup Guide
## Deep Learning Specialization — Python Environment Setup (Beginner-Friendly)

**Last updated:** 2026-05-03
**Environment name:** `deep_learning_env`
**Python version:** 3.12

---

## Table of Contents

1. [What is a Conda Environment?](#1-what-is-a-conda-environment)
2. [Why Use a Separate Environment?](#2-why-use-a-separate-environment)
3. [Install Anaconda or Miniconda](#3-install-anaconda-or-miniconda)
4. [Open the Terminal](#4-open-the-terminal)
5. [Create the Environment from environment.yml](#5-create-the-environment-from-environmentyml)
6. [Activate the Environment](#6-activate-the-environment)
7. [Install PyTorch (manual step required)](#7-install-pytorch-manual-step-required)
8. [Install Remaining Packages from requirements.txt](#8-install-remaining-packages-from-requirementstxt)
9. [Download NLTK Data](#9-download-nltk-data)
10. [Register the Environment as a Jupyter Kernel](#10-register-the-environment-as-a-jupyter-kernel)
11. [Select the Kernel in VS Code](#11-select-the-kernel-in-vs-code)
12. [Select the Kernel in Jupyter Notebook](#12-select-the-kernel-in-jupyter-notebook)
13. [Test Your Setup](#13-test-your-setup)
14. [Troubleshoot Common Issues](#14-troubleshoot-common-issues)
15. [Export an Updated Environment File](#15-export-an-updated-environment-file)

---

## 1. What is a Conda Environment?

A **conda environment** is an isolated folder on your computer that contains a specific version of Python and a set of packages (libraries). Think of it like a separate toolbox for each project.

- Everything in Environment A stays separate from Environment B.
- You can install, update, or delete packages in one environment without breaking another.
- Other students can recreate your exact environment from a file you share with them.

---

## 2. Why Use a Separate Environment?

| Reason | Explanation |
|---|---|
| Avoid conflicts | Two projects may need different versions of the same library. Environments prevent them from clashing. |
| Reproducibility | Share the `environment.yml` file and anyone can recreate your exact setup. |
| Easy cleanup | If something breaks, you can delete and recreate the environment in minutes. |
| Safety | Experiments in a course environment won't break your other Python projects. |

---

## 3. Install Anaconda or Miniconda

You need one of these tools to create and manage conda environments.

**Miniconda (recommended — smaller download):**
- Download from: https://docs.conda.io/en/latest/miniconda.html
- Choose the installer for **Windows 64-bit, Python 3.12**
- Run the installer and accept the default options
- Do **not** add conda to PATH when asked (use Anaconda Prompt instead)

**Anaconda (includes many pre-installed packages):**
- Download from: https://www.anaconda.com/download
- Larger download (~3 GB) but includes JupyterLab, VS Code integration, and many packages pre-installed

> **Already have Anaconda or Miniconda?** Skip to Step 4.

---

## 4. Open the Terminal

You need a terminal to run conda commands.

**On Windows:**
- Press the **Start** button and search for **Anaconda Prompt**
- Click **Anaconda Prompt** to open it
- You should see `(base)` at the start of the line — this means conda is ready

**In VS Code:**
- Open VS Code
- Press `Ctrl + `` ` (backtick) to open the integrated terminal
- Or go to **Terminal → New Terminal**
- Type `conda --version` to verify conda is available

---

## 5. Create the Environment from environment.yml

These steps use the `environment.yml` file included in this folder.

```bash
# Step 1 — Navigate to the folder containing environment.yml
cd "DeepLearning_Environment_requirements"

# Step 2 — Create the environment (this takes 5–15 minutes)
conda env create -f environment.yml
```

You will see a long list of packages being downloaded and installed. This is normal.

When it finishes, you should see:
```
done
To activate this environment, use:
    conda activate deep_learning_env
```

> **Tip:** If you see an error about a package not found, try replacing `conda-forge` with `defaults` in the `channels` section of `environment.yml`, or see Section 14 (Troubleshooting).

---

## 6. Activate the Environment

Every time you open a new terminal, you must activate the environment before using it.

```bash
conda activate deep_learning_env
```

The prompt will change from `(base)` to `(deep_learning_env)` — this confirms the environment is active.

To deactivate (return to base):
```bash
conda deactivate
```

---

## 7. Install PyTorch (manual step required)

PyTorch cannot be included in `environment.yml` because it requires a special install URL depending on whether you have a GPU or not.

**With the environment active**, run ONE of the following:

**Option A — CPU only (works on any computer, recommended for beginners):**
```bash
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
```

**Option B — NVIDIA GPU with CUDA 12.1 (only if you have an NVIDIA graphics card):**
```bash
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121
```

> **Not sure which to choose?** Pick Option A. The CPU version runs all course notebooks. GPU only provides speed benefits for large training jobs.

Verify PyTorch installed:
```bash
python -c "import torch; print(torch.__version__)"
```

---

## 8. Install Remaining Packages from requirements.txt

After PyTorch, install the remaining packages:

```bash
# Make sure you are in the correct folder
cd "DeepLearning_Environment_requirements"

# Install packages from requirements.txt
pip install -r requirements.txt
```

> If any package fails, install it individually:
> ```bash
> pip install <package-name>
> ```

---

## 9. Download NLTK Data

The NLTK library requires you to manually download language data files. Run this once:

```bash
python -c "import nltk; nltk.download('stopwords'); nltk.download('punkt'); nltk.download('punkt_tab')"
```

This downloads a few small files (~15 MB) needed for the NLP lessons (Lesson 12).

---

## 10. Register the Environment as a Jupyter Kernel

VS Code and Jupyter need to know about your new environment. Run this command with the environment active:

```bash
python -m ipykernel install --user --name deep_learning_env --display-name "Python (deep_learning_env)"
```

This creates a kernel entry that will appear in VS Code and Jupyter's kernel selector.

---

## 11. Select the Kernel in VS Code

1. Open a `.ipynb` notebook file in VS Code
2. Look at the top-right corner of the notebook — you will see a **kernel selector button** (it may say "Select Kernel" or show a Python version)
3. Click that button
4. A dropdown will appear — click **Python Environments...**
5. Select **Python (deep_learning_env)** from the list

> If you don't see the environment, restart VS Code and try again. Make sure you completed Step 10.

---

## 12. Select the Kernel in Jupyter Notebook

1. Launch JupyterLab from the terminal (with environment active):
   ```bash
   jupyter lab
   ```
2. Open or create a notebook
3. Click the kernel name in the top-right corner of the notebook (it may say "Python 3")
4. Select **Python (deep_learning_env)** from the list
5. Click **Select**

In the classic Jupyter Notebook interface:
- Go to **Kernel → Change Kernel → Python (deep_learning_env)**

---

## 13. Test Your Setup

Create a new notebook cell and run this code to verify the environment is working:

```python
# Test core packages
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import tensorflow as tf
import torch
import cv2
import sklearn
import nltk
import transformers

print("NumPy:", np.__version__)
print("Pandas:", pd.__version__)
print("TensorFlow:", tf.__version__)
print("PyTorch:", torch.__version__)
print("OpenCV:", cv2.__version__)
print("scikit-learn:", sklearn.__version__)
print("Transformers:", transformers.__version__)
print("\n✅ All packages loaded successfully!")
```

Expected output (versions may vary):
```
NumPy: 2.4.2
Pandas: 3.0.1
TensorFlow: 2.20.0
PyTorch: 2.x.x
OpenCV: 4.x.x
scikit-learn: 1.8.0
Transformers: 4.x.x

✅ All packages loaded successfully!
```

---

## 14. Troubleshoot Common Issues

### Problem: `conda: command not found` or `'conda' is not recognized`
**Fix:** You are not in an Anaconda Prompt, or conda was not added to PATH.
- Open **Anaconda Prompt** from the Start menu (Windows)
- Or run the Anaconda installer again and check "Add to PATH" (not recommended but works)

### Problem: `PackagesNotFoundError` during `conda env create`
**Fix:** A package is not available on the specified channel.
- Open `environment.yml` and move the problematic package to the `pip:` section
- Or try adding `- conda-forge` to the top of the `channels:` list

### Problem: `ModuleNotFoundError: No module named 'torch'`
**Fix:** PyTorch was not installed or the wrong environment is active.
1. Make sure `(deep_learning_env)` shows in your terminal prompt
2. Run the PyTorch pip install command from Step 7

### Problem: `ModuleNotFoundError: No module named 'cv2'`
**Fix:** opencv-python was not installed.
```bash
conda activate deep_learning_env
pip install opencv-python
```

### Problem: Kernel does not appear in VS Code
**Fix:** Re-register the kernel:
```bash
conda activate deep_learning_env
python -m ipykernel install --user --name deep_learning_env --display-name "Python (deep_learning_env)"
```
Then restart VS Code.

### Problem: `AttributeError: module 'numpy' has no attribute 'bool'`
**Fix:** This notebook uses deprecated NumPy 1.x syntax. Replace `np.bool` with `bool`, `np.int` with `int`, `np.float` with `float` in the notebook code.

### Problem: TensorFlow deprecation warnings about `keras.preprocessing`
**Fix:** This is a warning, not an error. The code will still run. The modern replacement is `tf.keras.utils.image_dataset_from_directory`, but the old API is still functional via the `tf-keras` compatibility package.

### Problem: Environment creation is very slow or hangs
**Fix:** Try using `mamba` for faster dependency solving:
```bash
conda install -n base -c conda-forge mamba
mamba env create -f environment.yml
```

### Problem: `OutOfMemoryError` or kernel crashes during BERT notebooks
**Fix:** BERT models are large. Close other applications to free RAM. If you have less than 8 GB of RAM, consider using a smaller model like `distilbert-base-uncased` instead of `bert-base-uncased`.

---

## 15. Export an Updated Environment File

After adding new packages, update your environment files so classmates can stay in sync.

**Export full environment (exact versions, best for reproducibility):**
```bash
conda activate deep_learning_env
conda env export > environment_exact.yml
```

**Export cross-platform friendly version (no build strings):**
```bash
conda env export --no-builds > environment_portable.yml
```

**Export only pip packages to requirements.txt:**
```bash
pip freeze > requirements_updated.txt
```

> **Tip:** Share `environment_portable.yml` with classmates. The `environment_exact.yml` may not work on different operating systems due to platform-specific build strings.

---

## Quick Reference Cheat Sheet

```bash
# Create environment
conda env create -f environment.yml

# Activate
conda activate deep_learning_env

# Install PyTorch (CPU)
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu

# Install remaining packages
pip install -r requirements.txt

# Download NLTK data
python -c "import nltk; nltk.download('stopwords'); nltk.download('punkt')"

# Register Jupyter kernel
python -m ipykernel install --user --name deep_learning_env --display-name "Python (deep_learning_env)"

# Deactivate when done
conda deactivate

# List all environments
conda env list

# Remove environment (if needed)
conda env remove -n deep_learning_env
```
