# Notebooks

This directory contains the Jupyter notebooks used for dataset inspection, baseline experiments, feature selection, and Binary White Shark Optimizer (WSO) development.

## Notebooks

| Notebook | Description |
|---|---|
| `01_data_inspection.ipynb` | Inspects the dataset, class distribution, missing values, and descriptive statistics. |
| `02_baseline_svm.ipynb` | Trains and evaluates an SVM classifier using all available features as the baseline. |
| `03_feature_selection_baselines.ipynb` | Applies Mutual Information feature selection and evaluates an SVM using the selected features. |
| `04_binary_wso.ipynb` | Experimental notebook for developing and testing the Binary WSO feature-selection implementation. |
| `04_binary_wso_final.ipynb` | Final experimental workflow for Binary WSO-based feature selection and comparison against the baseline SVM. |

## Execution Order

The notebooks are intended to be followed in this order:

1. `01_data_inspection.ipynb`
2. `02_baseline_svm.ipynb`
3. `03_feature_selection_baselines.ipynb`
4. `04_binary_wso.ipynb` — optional development notebook
5. `04_binary_wso_final.ipynb` — final experiment

The development notebook is optional and is not required to run the final experiment.

## Outputs

Generated results, tables, plots, and optimization logs are stored in the project's `results/` directory.

The notebooks may generate or update these files during execution.

## Environment

Install the project dependencies from the repository root before running the notebooks:

```bash
pip install -e .
```

Launch Jupyter Notebook or JupyterLab from the project environment to execute the notebooks.