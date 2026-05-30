# Torch_env Audit Report

Date: 2026-05-30

## Verdict

`torch_env` is designed as the PyTorch-only deep learning environment. It should be used instead of adding PyTorch into `deep_learning_env` or `mlt_env` when the goal is to avoid OpenMP runtime collisions.

## Design Choices

| Choice | Reason |
|---|---|
| Python 3.12 | Supported by current PyTorch and TensorFlow ecosystems; stable for course notebooks |
| PyTorch installed separately | PyTorch wheel source depends on CPU vs CUDA target |
| CUDA 12.8 file included | Matches PyTorch's current Windows GPU wheel option and your NVIDIA driver capability |
| Hugging Face training extras separated | Prevents `accelerate` from pulling a default PyPI `torch` before the CUDA wheel |
| Pillow installed by pip | Avoids a Windows `_imaging` DLL load issue when `torchvision` imports first |
| TensorFlow excluded | Avoids `libomp.dll` / `libiomp5md.dll` duplicate runtime issue |
| Jupyter included | Lets this environment appear as a notebook kernel |

## Validation Checklist

Run after setup:

```powershell
conda activate torch_env
python -m pip check
python -c "import torch; print(torch.__version__); print(torch.cuda.is_available())"
python -c "import torchvision, torchaudio, cv2, sklearn, skimage, nltk, transformers; print('imports OK')"
```

## Validation Results

Validated on 2026-05-30:

| Check | Result |
|---|---|
| `python -m pip check` | No broken requirements found |
| `torch.__version__` | `2.11.0+cu128` |
| `torch.cuda.is_available()` | `True` |
| GPU detected | `NVIDIA GeForce RTX 5070` |
| Import check | `torchvision`, `torchaudio`, `cv2`, `sklearn`, `skimage`, `nltk`, and `transformers` import successfully |
| Jupyter kernel | Registered as `Python (torch_env)` |

## Expected Course Coverage

| Topic | Status |
|---|---|
| PyTorch tensors/models | Ready after PyTorch install |
| Hugging Face PyTorch workflows | Ready |
| Image utilities | Ready |
| Video/image IO | Ready |
| TensorFlow/Keras workflows | Use `tensor_env` instead |

## Do Not Add

- `tensorflow`
- `tensorflow-intel`
- `tf-keras`
- `keras`

Those belong in `tensor_env`.
