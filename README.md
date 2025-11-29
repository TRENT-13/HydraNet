# Homework 1 (Deep Learning) — UV Workflow

This repo contains the notebook for Homework 1. Below are quick steps to set up the environment with [uv](https://github.com/astral-sh/uv) and run the notebook.

## Prerequisites
- Python 3.10+ installed locally.
- `uv` available (`pip install uv` or see uv docs).

## Install dependencies
Run from the repo root:
```bash
uv init --force  # creates pyproject.toml if missing
uv add pandas numpy matplotlib ipython scikit-learn torch
# If you want to run the notebook locally, also add Jupyter:
# uv add jupyter
```

## Activate the virtual environment
```bash
uv venv
source .venv/bin/activate  # on Windows: .venv\\Scripts\\activate
```

## Run the notebook
```bash
uv run jupyter notebook preproccess.ipynb
```
Run the training cell first (it populates `train_history`/`val_history`), then the plotting cell.

## Tips
- Use `uv run <cmd>` to execute any Python command with the env, e.g. `uv run python -m ipykernel install --user --name hw1`.
- Artifacts such as loss plots are saved under `artifacts/`.




if you have the basic stack for the DL feel free to run it, there wont needed the venv