# P07 — FastAPI Model Serving

Expose a delivery-time regression model through a validated prediction API.

**Academic coursework:** SCSE3040 Machine Learning Operations, Bennett University. This repository contains the practical notebook and student exercise work, based on the course lab materials.

## Concepts practiced

Model serialization; health and prediction endpoints; input validation; in-process API testing.

## Notebook

[Open the practical notebook](P07.ipynb)

## Run locally

Use the existing course Python environment, or create a virtual environment and install Jupyter plus the relevant libraries:

```bash
python -m pip install jupyter numpy pandas scikit-learn joblib fastapi uvicorn httpx
jupyter notebook
```

Open the notebook and execute the cells in order. Follow its environment checks and dataset setup; additional dependencies may be required. 

## Scope

This is a learning exercise, not a production deployment. Refer to notebook outputs and self-checks for results; execution has not been independently verified.

## Course source

[SCSE3040 lab materials](https://github.com/Bennett-MLOps-Lab/SCSE3040-Lab)
