# Torch_env

Purpose: a clean PyTorch environment for the Deep Learning Specialization lessons that need PyTorch, native-Windows GPU acceleration, Hugging Face tooling, image/video utilities, and Jupyter.

This environment intentionally excludes TensorFlow. The previous `libomp.dll` / `libiomp5md.dll` error came from loading multiple native OpenMP runtimes in one Python process. Keeping PyTorch and TensorFlow in separate environments is the clean fix.

## Files

- `environment.yml` - conda base environment definition for `torch_env`
- `requirements.txt` - non-Torch pip packages
- `requirements-torch-cu128.txt` - PyTorch CUDA 12.8 install file for your NVIDIA GPU
- `requirements-torch-cpu.txt` - CPU-only PyTorch fallback
- `requirements-huggingface-training.txt` - optional training utilities installed after PyTorch
- `environment_audit_report.md` - design notes, validation checklist, and troubleshooting

## When to Use This Environment

Use `torch_env` for:

- PyTorch lessons and notebooks
- Hugging Face examples that use PyTorch models
- GPU experiments on your RTX 5070
- image/video experiments where TensorFlow is not needed

Do not use this environment for TensorFlow/Keras capstones. Use `tensor_env` for those.

## Create the Environment

Open Anaconda Prompt or PowerShell with conda initialized:

```powershell
cd "D:\Python Env\Torch_env"
conda env create -f environment.yml
conda activate torch_env
```

## Install PyTorch

Recommended for your machine, based on your NVIDIA driver reporting CUDA capability 13.1 and PyTorch's current CUDA 12.8 wheel option:

```powershell
python -m pip install -r requirements-torch-cu128.txt
```

Optional, after PyTorch is installed:

```powershell
python -m pip install -r requirements-huggingface-training.txt
```

Fallback if CUDA install or import fails:

```powershell
python -m pip uninstall -y torch torchvision torchaudio
python -m pip install -r requirements-torch-cpu.txt
```

## Register the Jupyter Kernel

```powershell
python -m ipykernel install --user --name torch_env --display-name "Python (torch_env)"
```

## Validate the Environment

```powershell
python -m pip check
python -c "import sys; print(sys.executable)"
python -c "import torch; print(torch.__version__); print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'CPU only')"
python -c "import torchvision, torchaudio, cv2, sklearn, skimage, nltk, transformers; print('torch_env imports OK')"
```

Expected result for the CUDA path:

- `pip check` reports no broken requirements
- `sys.executable` points to `...\miniconda3\envs\torch_env\python.exe`
- `torch.cuda.is_available()` returns `True`
- device name prints your NVIDIA GPU

## Download NLTK Data

Run once:

```powershell
python -c "import nltk; nltk.download('stopwords'); nltk.download('punkt'); nltk.download('punkt_tab')"
```

## VS Code / Jupyter Use

1. Open the notebook.
2. Click the kernel selector.
3. Pick `Python (torch_env)`.
4. Restart the kernel after switching.

## Troubleshooting

### OpenMP duplicate runtime error

If you see:

```text
OMP: Error #15: Initializing libomp.dll, but found libiomp5md.dll already initialized.
```

you are probably importing PyTorch in an environment that also carries TensorFlow or Intel-linked native packages. Do not set `KMP_DUPLICATE_LIB_OK=TRUE` as a permanent fix. Confirm the interpreter:

```powershell
where python
python -c "import sys; print(sys.executable)"
```

Then recreate or switch to `torch_env`.

### CUDA returns False

Check the GPU driver:

```powershell
nvidia-smi
```

Then confirm you installed from `requirements-torch-cu128.txt`, not the CPU file.

### If package resolution fails

Delete and recreate the environment rather than layering random fixes:

```powershell
conda deactivate
conda env remove -n torch_env
conda env create -f environment.yml
conda activate torch_env
python -m pip install -r requirements-torch-cu128.txt
```

## Source References

- PyTorch official install selector: https://pytorch.org/get-started/
- TensorFlow install notes explain that modern Windows-native TensorFlow is CPU-only for GPU support beyond TF 2.10; this is one reason `torch_env` and `tensor_env` are separated.

## Implementation Note

`pillow` is installed from pip in this environment. During validation, the conda Pillow build could import by itself, but `torchvision` as the first import hit a Windows `_imaging` DLL load error. Reinstalling the PyPI Pillow wheel fixed the import order issue, so the spec keeps Pillow in `requirements.txt`.
