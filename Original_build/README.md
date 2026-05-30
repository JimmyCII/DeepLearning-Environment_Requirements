# Deep Learning Environment Requirements

Shareable environment setup for Deep Learning Specialization notebooks.

## Files in this repo

- `environment.yml` - Conda environment definition (`deep_learning_env`)
- `requirements.txt` - pip package list for course notebook dependencies
- `README_environment_setup.md` - beginner-friendly step-by-step setup guide
- `environment_audit_report.md` - package audit findings and compatibility notes

## Quick start

```bash
# 1) create environment
conda env create -f environment.yml

# 2) activate environment
conda activate deep_learning_env

# 3) install PyTorch CPU wheels (or switch to CUDA command in docs)
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu

# 4) install requirements
pip install -r requirements.txt

# 5) register Jupyter kernel
python -m ipykernel install --user --name deep_learning_env --display-name "Python (deep_learning_env)"
```

## Notes

- Course labs are the default delivery path; this repo is for local setup flexibility.
- See `README_environment_setup.md` for troubleshooting and validation steps.
