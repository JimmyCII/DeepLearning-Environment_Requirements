# DeepLearning Environment Requirements

Conda and pip environment specifications for running Deep Learning Specialization notebooks locally on Windows.

This repository is organized around two clean Python environments:

- `Torch_env/` for PyTorch, Hugging Face, image/video tooling, and native Windows NVIDIA GPU work.
- `Original_build/Tensor_env/` for TensorFlow, Keras, CNN, transfer learning, autoencoder, NLP, and TensorFlow-backed capstone notebooks.

The environments are intentionally separated. Keeping TensorFlow and PyTorch out of the same Python process avoids common Windows native runtime conflicts, especially duplicate OpenMP DLL errors such as `libomp.dll` / `libiomp5md.dll`.

## Repository Layout

| Path | Purpose |
| --- | --- |
| `Torch_env/` | Current PyTorch-first environment. Includes CUDA 12.8, CPU fallback, optional Hugging Face training requirements, and validation notes. |
| `Original_build/Tensor_env/` | Current TensorFlow/Keras environment. Native Windows TensorFlow is treated as CPU-only; use WSL2 later if TensorFlow GPU is needed. |
| `Original_build/` | Preserved original combined environment (`deep_learning_env`) and beginner setup guide. Useful as historical reference, but not the recommended default. |
| `LICENSE` | Repository license. |

## Which Environment Should I Use?

Use `Torch_env` when a notebook or experiment uses:

- PyTorch
- `torchvision` or `torchaudio`
- Hugging Face models running on PyTorch
- NVIDIA GPU acceleration on native Windows
- image or video experiments that do not need TensorFlow

Use `tensor_env` when a notebook or experiment uses:

- TensorFlow
- Keras
- TensorFlow/Keras CNN notebooks
- transfer learning assignments
- autoencoder work
- TensorFlow-backed NLP
- Session 9 customer churn ANN capstone

Use the preserved `deep_learning_env` in `Original_build/` only when you specifically want the older combined setup. For new work, prefer the split environments.

## Quick Start: PyTorch Environment

Open Anaconda Prompt or PowerShell with conda initialized:

```powershell
cd "D:\Python Env\DeepLearning_Environment_requirements\Torch_env"
conda env create -f environment.yml
conda activate torch_env
python -m pip install -r requirements-torch-cu128.txt
python -m pip install -r requirements-huggingface-training.txt
python -m ipykernel install --user --name torch_env --display-name "Python (torch_env)"
```

If CUDA install or import fails, use the CPU fallback:

```powershell
python -m pip uninstall -y torch torchvision torchaudio
python -m pip install -r requirements-torch-cpu.txt
```

Validate:

```powershell
python -m pip check
python -c "import torch; print(torch.__version__); print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'CPU only')"
python -c "import torchvision, torchaudio, cv2, sklearn, skimage, nltk, transformers; print('torch_env imports OK')"
```

See `Torch_env/README.md` for full setup notes and troubleshooting.

## Quick Start: TensorFlow Environment

Open Anaconda Prompt or PowerShell with conda initialized:

```powershell
cd "D:\Python Env\DeepLearning_Environment_requirements\Original_build\Tensor_env"
conda env create -f environment.yml
conda activate tensor_env
python -m ipykernel install --user --name tensor_env --display-name "Python (tensor_env)"
```

Validate:

```powershell
python -m pip check
python -c "import tensorflow as tf; print(tf.__version__); print(tf.config.list_physical_devices())"
python -c "import keras, tf_keras, keras_tuner, scikeras, cv2, sklearn, skimage, nltk, transformers; print('tensor_env imports OK')"
```

See `Original_build/Tensor_env/README.md` for full setup notes and troubleshooting.

## One-Time NLTK Data Setup

Run this once in each environment that needs NLP notebooks:

```powershell
python -c "import nltk; nltk.download('stopwords'); nltk.download('punkt'); nltk.download('punkt_tab')"
```

## VS Code and Jupyter

After registering the kernels, select the matching kernel inside each notebook:

- `Python (torch_env)` for PyTorch notebooks
- `Python (tensor_env)` for TensorFlow/Keras notebooks

Restart the notebook kernel after switching environments.

## Troubleshooting Priorities

If imports fail or a notebook uses the wrong packages:

1. Confirm the active conda environment with `conda info --envs`.
2. Confirm the interpreter path with `python -c "import sys; print(sys.executable)"`.
3. Confirm the selected Jupyter kernel matches the environment.
4. Recreate the environment cleanly instead of layering unrelated fixes.

If you see an OpenMP duplicate runtime error, do not use `KMP_DUPLICATE_LIB_OK=TRUE` as a permanent fix. Switch to the correct split environment or recreate it from the folder-specific `environment.yml`.

## Documentation

- `Torch_env/README.md` - PyTorch setup, CUDA install, CPU fallback, validation, and troubleshooting.
- `Original_build/Tensor_env/README.md` - TensorFlow/Keras setup, validation, and Windows GPU notes.
- `Original_build/README_environment_setup.md` - beginner-friendly guide for the older combined environment.
- `Original_build/README.md` - short overview of the original combined environment.

## Maintenance Notes

- Keep TensorFlow-specific packages in `Original_build/Tensor_env/`.
- Keep PyTorch-specific packages in `Torch_env/`.
- Update folder-level README files when changing an environment spec.
- Re-run the validation commands after changing `environment.yml` or any requirements file.
