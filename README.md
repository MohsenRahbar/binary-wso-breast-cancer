# Binary White Shark Optimizer for Breast Cancer Feature Selection

An experimental machine learning project exploring binary metaheuristic optimization for feature selection in breast cancer classification using the White Shark Optimizer (WSO) and Support Vector Machine (SVM).

<p align="center">
  <img src="https://img.shields.io/badge/Python-Machine%20Learning-blue?style=flat-square" alt="Python Machine Learning">
  <img src="https://img.shields.io/badge/Algorithm-Binary%20WSO-purple?style=flat-square" alt="Binary WSO">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-orange?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT License">
</p>

---

## Overview

Feature selection is an important step in machine learning, particularly when working with datasets containing redundant, correlated, or less informative features. Reducing the feature space can potentially improve model efficiency, reduce complexity, and maintain or improve predictive performance.

This project investigates the application of a Binary White Shark Optimizer (WSO) for feature selection on the Breast Cancer Wisconsin Diagnostic dataset. The optimization process searches for feature subsets while balancing classification performance and the number of selected features.

A Support Vector Machine (SVM) classifier is used to evaluate the selected subsets and compare the optimization-based approach with baseline classification and feature-selection methods.

## Objectives

- Establish baseline classification performance using all available features.
- Explore conventional feature-selection approaches.
- Implement a binary optimization approach based on the White Shark Optimizer.
- Reduce the feature space while maintaining classification performance.
- Compare the selected feature subset against baseline experiments.
- Analyze the optimization process and experimental results.

## Dataset

The experiments use the Breast Cancer Wisconsin Diagnostic dataset available through `scikit-learn`.

| Property | Description |
|---|---|
| Dataset | Breast Cancer Wisconsin Diagnostic (WDBC) |
| Samples | 569 |
| Input Features | 30 |
| Classes | 2 |
| Task | Binary Classification |
| Data Source | scikit-learn |

The dataset contains numerical features computed from digitized images of breast mass samples. The target labels represent malignant and benign diagnoses.

## Methodology

The experimental workflow is divided into several stages.

### 1. Data Inspection

The dataset is inspected to understand its structure, feature properties, target distribution, and general characteristics before model development.

### 2. Baseline Classification

An SVM classifier is trained using the complete feature set to establish a reference performance for the classification task.

### 3. Baseline Feature Selection

Baseline feature-selection methods are evaluated to investigate the effect of reducing the input feature space and to provide comparison points for the optimizer.

### 4. Binary White Shark Optimizer

The Binary White Shark Optimizer is used to search for a subset of features.

Each candidate solution is represented as a binary vector:

- `1` — feature is selected
- `0` — feature is excluded

The optimizer searches for feature subsets that minimize a fitness function balancing classification error and subset size.

### Objective Function

The optimization objective is formulated as:

\[
J(S)=\alpha E(S)+\beta\frac{|S|}{d}
\]

Where:

- \(S\) represents the selected feature subset.
- \(E(S)\) represents the classification error associated with the subset.
- \(|S|\) is the number of selected features.
- \(d\) is the total number of available features.
- \(\alpha\) controls the contribution of classification error.
- \(\beta\) controls the feature-selection penalty.

The objective is to find a feature subset that minimizes classification error while discouraging unnecessarily large feature sets.

### 5. Model Evaluation

The selected feature subset is evaluated using an SVM classifier and compared against the baseline model trained with all features.

The evaluation metrics include:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- Number of selected features

## Experimental Results

The following table summarizes the current experimental results on the held-out test set.

### Performance Comparison

| Metric | Baseline SVM | WSO + SVM |
|---|---:|---:|
| Features | 30 | 17 |
| Accuracy | 0.9737 | 0.9825 |
| Precision | 1.0000 | 1.0000 |
| Recall | 0.9286 | 0.9524 |
| F1-score | 0.9630 | 0.9756 |

### Confusion Matrices

**Baseline SVM — 30 Features**

```text
[[72,  0],
 [ 3, 39]]
```

**WSO + SVM — 17 Features**

```text
[[72,  0],
 [ 2, 40]]
```

In the current experimental run, the WSO-based approach reduced the feature set from 30 to 17 features and achieved higher reported classification metrics than the baseline SVM.

These results represent a preliminary experiment and should not be interpreted as conclusive evidence of generalization improvement. Repeated experiments and more robust validation are required.

## Project Structure

```text
binary-wso-breast-cancer/
│
├── article/
│   └── review_article.pdf
│
├── notebooks/
│   ├── 01_data_inspection.ipynb
│   ├── 02_baseline_svm.ipynb
│   ├── 03_feature_selection_baselines.ipynb
│   ├── 04_binary_wso.ipynb
│   ├── 04_binary_wso_final.ipynb
│   └── results/
│       └── dataset_info.csv
│
├── results/
│   ├── figures/
│   ├── logs/
│   │   └── optimization_log.txt
│   └── tables/
│       ├── baseline_svm.csv
│       └── dataset_info.csv
│
├── LICENSE
├── README.md
└── pyproject.toml
```

| Path | Description |
|---|---|
| `article/` | Research reference material |
| `notebooks/` | Data inspection, baseline experiments, and WSO implementation |
| `notebooks/results/` | Notebook-generated dataset information |
| `results/figures/` | Generated visualizations |
| `results/logs/` | Experiment and optimization logs |
| `results/tables/` | Metrics and tabular results |
| `pyproject.toml` | Project metadata, dependencies, and tool configuration |

## Installation

### Clone the Repository

```bash
git clone https://github.com/MohsenRahbar/binary-wso-breast-cancer.git
cd binary-wso-breast-cancer
```

### Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the virtual environment:

**Linux / macOS**

```bash
source .venv/bin/activate
```

**Windows**

```powershell
.venv\Scripts\activate
```

### Install the Project

Install the project and its dependencies defined in `pyproject.toml`:

```bash
pip install -e .
```

### Launch Jupyter

```bash
jupyter notebook
```

## Usage

The notebooks are organized according to the experimental workflow.

| Notebook | Purpose |
|---|---|
| `01_data_inspection.ipynb` | Dataset inspection and exploratory analysis |
| `02_baseline_svm.ipynb` | Baseline SVM classification using all features |
| `03_feature_selection_baselines.ipynb` | Baseline feature-selection experiments |
| `04_binary_wso.ipynb` | Earlier WSO implementation and experimentation |
| `04_binary_wso_final.ipynb` | Final WSO experiment and feature-subset evaluation |

For a complete experimental workflow, run the notebooks in sequence, starting with dataset inspection and ending with the final WSO experiment.

## Results and Visualization

Experiment outputs are organized under the `results/` directory.

The directory is intended to contain generated artifacts such as:

- Classification performance tables
- Feature-selection comparisons
- Optimization logs
- Convergence curves
- Confusion matrices
- Experimental visualizations

Results and visualizations should be generated from actual experiment executions to maintain reproducibility and traceability.

## Limitations

- The current performance comparison is based on a single held-out evaluation split.
- Metaheuristic optimization can be affected by random initialization and optimizer parameter settings.
- The implementation is experimental and has not been established as an exact reproduction of every detail of the original WSO algorithm.
- The current results require validation across multiple independent runs.
- The dataset is relatively small and does not represent the full variability of real-world clinical data.
- Improved performance on the current test split does not establish clinical applicability.

## Future Work

Potential directions for further investigation include:

- Repeated stratified cross-validation
- Multiple independent optimizer runs
- Statistical significance testing
- Parameter sensitivity analysis
- Comparison with additional metaheuristic algorithms
- Optimization stability analysis
- Convergence behavior analysis
- Robust evaluation of selected feature subsets

## References

- Breast Cancer Wisconsin Diagnostic dataset — `scikit-learn`
- White Shark Optimizer (WSO) — research reference included in `article/`

## Disclaimer

This project is intended for educational and research purposes only. It is not a medical diagnostic system and must not be used for clinical decision-making.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
