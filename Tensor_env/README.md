# Tensor_env

Purpose: a clean TensorFlow/Keras environment for the Deep Learning Specialization TensorFlow, Keras, CNN, transfer learning, autoencoder, NLP, and capstone notebooks.

This environment intentionally excludes PyTorch. Keeping TensorFlow and PyTorch separated avoids native OpenMP DLL conflicts on Windows.

## Files

- `environment.yml` - conda base environment definition for `tensor_env`
- `requirements.txt` - TensorFlow/Keras and course pip dependencies
- `environment_audit_report.md` - design notes, validation checklist, and troubleshooting

## When to Use This Environment

Use `tensor_env` for:

- TensorFlow lessons
- Keras Sequential and Functional API notebooks
- CNN and transfer learning assignments
- autoencoder capstones
- Session 9 customer churn ANN capstone
- TensorFlow-backed NLP work

Use `torch_env` for PyTorch lessons and GPU PyTorch work.

## Important Windows GPU Note

Modern native-Windows TensorFlow packages are CPU-only for GPU training. TensorFlow GPU support for current versions is expected through Linux or WSL2. This is from TensorFlow's official install guidance.

That means `tensor_env` is intentionally a native-Windows CPU TensorFlow environment. Your NVIDIA GPU should be used from `torch_env` for PyTorch, or from a separate WSL2 TensorFlow environment if you later want TensorFlow GPU.

## Create the Environment

Open Anaconda Prompt or PowerShell with conda initialized:

```powershell
cd "D:\Python Env\Tensor_env"
conda env create -f environment.yml
conda activate tensor_env
```

## Register the Jupyter Kernel

```powershell
python -m ipykernel install --user --name tensor_env --display-name "Python (tensor_env)"
```

## Validate the Environment

```powershell
python -m pip check
python -c "import sys; print(sys.executable)"
python -c "import tensorflow as tf; print(tf.__version__); print(tf.config.list_physical_devices())"
python -c "import keras, tf_keras, keras_tuner, scikeras, cv2, sklearn, skimage, nltk, transformers; print('tensor_env imports OK')"
```

Expected result:

- `pip check` reports no broken requirements
- `sys.executable` points to `...\miniconda3\envs\tensor_env\python.exe`
- TensorFlow imports without the OpenMP duplicate-runtime error
- TensorFlow lists CPU devices on native Windows

## Download NLTK Data

Run once:

```powershell
python -c "import nltk; nltk.download('stopwords'); nltk.download('punkt'); nltk.download('punkt_tab')"
```

## VS Code / Jupyter Use

1. Open the notebook.
2. Click the kernel selector.
3. Pick `Python (tensor_env)`.
4. Restart the kernel after switching.

## Capstone Session 9 Quick Check

From the repository root:

```powershell
conda activate tensor_env
cd "D:\ai_knowledge_operating_system"
jupyter lab
```

Open:

```text
wiki/projects/notebooks/capstone-session-9-churn-ann-starter.ipynb
```

Select kernel:

```text
Python (tensor_env)
```

## Troubleshooting

### TensorFlow imports but no GPU appears

That is expected on native Windows with modern TensorFlow. Use CPU TensorFlow here, or create a separate WSL2 TensorFlow GPU environment later.

### OpenMP duplicate runtime error

If you see:

```text
OMP: Error #15: Initializing libomp.dll, but found libiomp5md.dll already initialized.
```

confirm you did not install PyTorch into `tensor_env`:

```powershell
python -c "import importlib.util; print(importlib.util.find_spec('torch'))"
```

If PyTorch is present, recreate `tensor_env` cleanly rather than trying to patch around it.

### If package resolution fails

Delete and recreate the environment:

```powershell
conda deactivate
conda env remove -n tensor_env
conda env create -f environment.yml
conda activate tensor_env
```

## Source References

- TensorFlow official install guide: https://www.tensorflow.org/install
- TensorFlow pip/GPU guide: https://www.tensorflow.org/install/gpu
- PyTorch official install selector: https://pytorch.org/get-started/
