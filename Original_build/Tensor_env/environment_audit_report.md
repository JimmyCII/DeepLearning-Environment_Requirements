# Tensor_env Audit Report

Date: 2026-05-30

## Verdict

`tensor_env` is designed as the TensorFlow/Keras-only environment for native Windows. It should be used for course notebooks that need TensorFlow and Keras, while PyTorch should stay in `torch_env`.

## Design Choices

| Choice | Reason |
|---|---|
| Python 3.12 | Supported by TensorFlow and stable for course notebooks |
| TensorFlow pinned to 2.21.x | Keeps TensorFlow and `tf-keras` aligned |
| PyTorch excluded | Avoids duplicate OpenMP runtime collision |
| Native Windows CPU TensorFlow | Current TensorFlow guidance does not provide modern native-Windows GPU TensorFlow |
| Jupyter included | Lets this environment appear as a notebook kernel |

## Validation Checklist

Run after setup:

```powershell
conda activate tensor_env
python -m pip check
python -c "import tensorflow as tf; print(tf.__version__); print(tf.config.list_physical_devices())"
python -c "import keras, tf_keras, keras_tuner, scikeras, cv2, sklearn, skimage, nltk, transformers; print('imports OK')"
```

## Validation Results

Validated on 2026-05-30:

| Check | Result |
|---|---|
| `python -m pip check` | No broken requirements found |
| `tensorflow.__version__` | `2.21.0` |
| TensorFlow devices | CPU device detected; native-Windows TensorFlow GPU unavailable as expected |
| PyTorch presence | `False` |
| Import check | `keras`, `tf_keras`, `keras_tuner`, `scikeras`, `cv2`, `sklearn`, `skimage`, `nltk`, and `transformers` import successfully |
| Jupyter kernel | Registered as `Python (tensor_env)` |

## Expected Course Coverage

| Topic | Status |
|---|---|
| TensorFlow/Keras ANN | Ready |
| CNN and transfer learning | Ready |
| Autoencoder workflows | Ready |
| NLP tokenizers / Transformers utilities | Ready |
| PyTorch lesson | Use `torch_env` instead |

## Do Not Add

- `torch`
- `torchvision`
- `torchaudio`

Those belong in `torch_env`.
