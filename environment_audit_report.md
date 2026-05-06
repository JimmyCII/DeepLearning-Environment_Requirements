# Environment Audit Report
## Deep Learning Specialization – `mlt_env` Readiness Assessment

**Audit Date:** 2026-05-03
**Evaluated Environment:** `mlt_env`
**Reference Files:** `mltpip.listxt.txt`, `MLTensorflow.yaml`
**Course Folder:** `Deep Learning Specialization`
**Notebooks Audited:** 31 notebooks across 13 lessons + 4 capstone sessions

---

## 1. Overall Readiness Verdict

> **⚠️ PARTIALLY READY — 9 packages missing, 1 requires manual PyTorch setup**
>
> `mlt_env` covers the TensorFlow/Keras core track well. It is **not ready** for the
> PyTorch lesson (Lesson 6), object-detection work with YOLO (Lesson 10), NLP/BERT
> notebooks (Lesson 12), or video classification (Lesson 11) without additional installs.

---

## 2. Required Packages Found in Notebooks

Extracted from all 31 `.ipynb` files using import scanning.

| Import Seen in Notebook | Installable Package Name | Category |
|---|---|---|
| `import numpy as np` | `numpy` | Core |
| `import pandas as pd` | `pandas` | Core |
| `import matplotlib.pyplot as plt` | `matplotlib` | Core |
| `import seaborn as sns` | `seaborn` | Core |
| `from scipy.stats import zscore` | `scipy` | Core |
| `from sklearn.*` | `scikit-learn` | ML |
| `import tensorflow as tf` | `tensorflow` | Deep Learning |
| `from tensorflow.keras.*` | `tensorflow` | Deep Learning |
| `from keras.*` (standalone) | `keras` (via tensorflow) | Deep Learning |
| `import keras_tuner` | `keras-tuner` | Deep Learning |
| `from scikeras.wrappers import KerasClassifier` | `scikeras` | Deep Learning |
| `import torch` | `torch` (PyTorch) | Deep Learning |
| `import torchvision` | `torchvision` | Deep Learning |
| `from torch import nn` | `torch` | Deep Learning |
| `import cv2` | `opencv-python` | Computer Vision |
| `from PIL import Image` | `pillow` | Computer Vision |
| `from skimage import io` | `scikit-image` | Computer Vision |
| `from imutils import paths` | `imutils` | Computer Vision |
| `import imageio` | `imageio` | Computer Vision |
| `import nltk` | `nltk` | NLP |
| `from transformers import BertTokenizer` | `transformers` | NLP |
| `from sympy import symbols, diff` | `sympy` | Math |
| `from tqdm import tqdm` | `tqdm` | Utility |
| `import requests` | `requests` | Utility |
| `from six.moves import urllib` | `six` | Utility |
| `import IPython` | `ipython` | Jupyter |

**Standard library imports (no install needed):**
`csv`, `glob`, `itertools`, `os`, `pathlib`, `random`, `shutil`, `sys`, `math`

---

## 3. Packages Already Installed in `mlt_env` ✅

| Package | Version in mlt_env | Status |
|---|---|---|
| numpy | 2.4.2 | ✅ Installed |
| pandas | 3.0.1 | ✅ Installed |
| matplotlib | 3.10.8 | ✅ Installed |
| seaborn | 0.13.2 | ✅ Installed |
| scipy | 1.17.0 | ✅ Installed |
| scikit-learn | 1.8.0 | ✅ Installed |
| tensorflow | 2.20.0 | ✅ Installed |
| keras | 3.13.2 | ✅ Installed |
| keras-tuner | 1.4.8 | ✅ Installed |
| pillow | 12.1.1 | ✅ Installed |
| tqdm | 4.67.3 | ✅ Installed |
| requests | 2.32.5 | ✅ Installed |
| six | 1.17.0 | ✅ Installed |
| ipython | 9.10.0 | ✅ Installed |
| ipykernel | 7.2.0 | ✅ Installed |
| ipywidgets | 8.1.8 | ✅ Installed |
| sympy | — | ⚠️ Not in pip list — verify manually |
| tf-keras | 2.20.1 | ✅ Installed (legacy API shim) |

---

## 4. Packages Missing from `mlt_env` ❌

These are required by notebooks but absent from both reference files.

| Package | Needed For | Install Command |
|---|---|---|
| `torch` (PyTorch) | Lesson 6 – PyTorch notebooks | See PyTorch note below |
| `torchvision` | Lesson 6 – Fashion MNIST, MNIST | See PyTorch note below |
| `opencv-python` (cv2) | Lesson 10 – YOLO object detection, Lesson 8 image work | `pip install opencv-python` |
| `imutils` | Lesson 10 – YOLO, bounding boxes | `pip install imutils` |
| `imageio` | Lesson 11 – Video classification | `pip install imageio` |
| `scikit-image` (skimage) | Lesson 8 – Working with image data | `pip install scikit-image` |
| `nltk` | Lesson 12 – BERT intro, text classification | `pip install nltk` |
| `transformers` | Lesson 12 – BERT, pipeline API | `pip install transformers` |
| `scikeras` | Lesson 7 – Hyperparameter tuning LEP | `pip install scikeras` |

> **PyTorch Install Note:**
> PyTorch is not on conda-forge and must be installed via pip. Run ONE of:
> ```
> # CPU-only (works everywhere, recommended for learning):
> pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
>
> # NVIDIA GPU with CUDA 12.1:
> pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121
> ```

---

## 5. Packages That May Need Version Updates ⚠️

| Package | Version in mlt_env | Concern |
|---|---|---|
| numpy | 2.4.2 | NumPy 2.x is a breaking-change release. Most packages in mlt_env have been updated for NumPy 2 compatibility, but older notebooks or community code may fail with `np.bool`, `np.int`, `np.float` deprecation errors. |
| tensorflow | 2.20.0 | Current. However, `tensorflow.keras.preprocessing` (used in Lesson 11 and 12 notebooks for `Tokenizer`, `pad_sequences`, `ImageDataGenerator`) is deprecated. The `tf_keras` 2.20.1 shim is installed and covers this. |
| keras | 3.13.2 | Standalone Keras 3.x changed the import structure. `from keras.applications.vgg16 import VGG16` and `from keras.layers import Dense` are used directly in some notebooks — these work in Keras 3.x, but if a notebook is designed for Keras 2.x there may be subtle API differences. |
| scikeras | Not installed | When installing, pin to `>=0.12` to ensure Keras 3.x compatibility. |

---

## 6. Potential Compatibility Risks 🔴

| Risk | Severity | Detail |
|---|---|---|
| PyTorch entirely absent | 🔴 High | Lesson 6 will not run at all without torch + torchvision. |
| NLTK data not downloaded | 🔴 High | After installing nltk, you must also run `nltk.download('stopwords')` in a notebook or terminal before Lesson 12 NLP notebooks will work. |
| transformers model downloads | 🟡 Medium | BERT notebooks (Lesson 12) download model weights from Hugging Face (~400 MB). Requires internet access and may be slow first run. |
| NumPy 2.x breaking changes | 🟡 Medium | NumPy removed legacy type aliases (`np.bool`, `np.int`, `np.float`, `np.complex`). If any notebook uses these, they will raise `AttributeError`. The fix is to use Python built-in types (`bool`, `int`, `float`). |
| Keras 3.x preprocessing deprecation | 🟡 Medium | `from tensorflow.keras.preprocessing.image import ImageDataGenerator` is deprecated in Keras 3. The `tf_keras` shim handles this, but some users may see deprecation warnings. Use `tf.keras.utils.image_dataset_from_directory` as the modern replacement. |
| opencv-python + headless conflict | 🟡 Medium | `opencv-python` and `opencv-python-headless` cannot be installed together. If your system has either already, check for conflicts before installing. |
| scikeras + Keras 3.x | 🟡 Medium | scikeras >= 0.12 is required for Keras 3 compatibility. Do not install older versions. |
| GPU / CUDA | 🟢 Low | Notebooks run on CPU without GPU. If GPU is available, configure tensorflow-gpu and the CUDA-enabled PyTorch wheel separately. |

---

## 7. Packages in `mlt_env` Not Required by Course Notebooks

These are present in mlt_env but not imported in any course notebook. They are not a problem — they were likely installed for other projects and do not conflict.

| Package | Note |
|---|---|
| catboost | Gradient boosting — not used here |
| xgboost | Gradient boosting — not used here |
| statsmodels | Statistical modeling — not used here |
| plotly | Interactive plots — not used here |
| pyarrow | Columnar data — not used here |
| pymongo | MongoDB client — not used here |
| sqlalchemy | Database ORM — not used here |
| apache-beam | Data pipelines — not used here |
| tensorboard | TF visualization — not used here but available |
| tensorflow-gnn | Graph neural networks — not used here |

---

## 8. Recommended Environment Strategy

**Option A — Extend mlt_env (quickest, no new environment)**
Add the 9 missing packages directly to mlt_env. This keeps your existing work intact and just fills the gaps. Downside: mlt_env becomes a large mixed environment.

```bash
conda activate mlt_env
pip install opencv-python imutils imageio scikit-image nltk transformers scikeras
# Then PyTorch (CPU):
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
# Then download NLTK data:
python -c "import nltk; nltk.download('stopwords'); nltk.download('punkt')"
```

**Option B — Create fresh `deep_learning_env` (recommended for sharing/reproducibility)**
Use the `environment.yml` file provided in this folder to create a clean, minimal environment scoped only to this course. Best for sharing with classmates.

```bash
conda env create -f environment.yml
conda activate deep_learning_env
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
python -m ipykernel install --user --name deep_learning_env --display-name "Python (deep_learning_env)"
```

**Recommendation:** Use Option A if you want to start quickly. Use Option B for a clean shareable environment.

---

## 9. Assumptions Made

1. The pip list in `mltpip.listxt.txt` accurately reflects the current state of `mlt_env`.
2. `sympy` is not shown in the pip list but may be present as a transitive dependency of another package (e.g., tensorflow). **Manually verify with:** `pip show sympy`
3. PyTorch does not need GPU support unless the user has an NVIDIA card and wishes to use it.
4. BERT model weights are downloaded at runtime from Hugging Face — internet access is assumed.
5. `from keras.applications.vgg16 import VGG16` and similar standalone `keras.*` imports are from Keras 3.x (which is installed), not the old standalone Keras 2.x package.
6. Python 3.12 (from MLTensorflow.yaml) is the target Python version. TF 2.20, PyTorch 2.x, and all listed packages support Python 3.12.

---

## 10. Files Created in This Audit

| File | Purpose |
|---|---|
| `README_environment_setup.md` | Beginner-friendly setup guide — how to create and use the environment |
| `requirements.txt` | pip-installable package list for the course |
| `environment.yml` | Conda environment definition (`deep_learning_env`) |
| `environment_audit_report.md` | This file — full audit results and recommendations |
