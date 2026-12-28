# Linear Regression from Scratch

A beginner-friendly tutorial for learning linear regression and gradient descent using NumPy and pandas. The examples implement the math directly instead of using a machine-learning library.

## Tutorials

1. [Simple linear regression](notebooks/01_simple_linear_regression.ipynb) - predict stopping distance from car speed.
2. [Multiple linear regression](notebooks/02_multiple_linear_regression.ipynb) - predict California housing values from multiple features.

## Getting started

```bash
python -m venv .venv
```

Activate the environment:

- Windows: `.venv\Scripts\activate`
- macOS/Linux: `source .venv/bin/activate`

Then install dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open `notebooks/` in JupyterLab and run the notebooks from top to bottom.

## Project structure

```text
.
|-- data/
|   |-- cars.csv
|   `-- housing.csv
|-- notebooks/
|   |-- 01_simple_linear_regression.ipynb
|   `-- 02_multiple_linear_regression.ipynb
|-- README.md
`-- requirements.txt
```
