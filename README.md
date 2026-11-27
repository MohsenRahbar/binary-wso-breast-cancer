# Binary White Shark Optimizer for Breast Cancer Feature Selection

An experimental machine learning project investigating metaheuristic feature selection using a Binary White Shark Optimizer (WSO) for breast cancer classification. The selected feature subsets are evaluated using a Support Vector Machine (SVM) classifier and compared against baseline feature-selection approaches.

## Overview

High-dimensional datasets may contain redundant or less informative features that increase model complexity without necessarily improving predictive performance.

This project explores the use of a Binary White Shark Optimizer (WSO) to search for a compact subset of features from the Breast Cancer Wisconsin Diagnostic dataset. The optimization process aims to balance classification performance with feature-subset size.

The selected features are evaluated using a Support Vector Machine (SVM) classifier and compared with baseline approaches to investigate whether optimization can improve classification performance while reducing the number of input features.

## Dataset

The project uses the **Breast Cancer Wisconsin Diagnostic (WDBC)** dataset provided by scikit-learn.

| Property | Value |
|---|---|
| Dataset | Breast Cancer Wisconsin Diagnostic |
| Samples | 569 |
| Features | 30 |
| Classes | 2 |
| Classification Type | Binary classification |
| Source | scikit-learn |

The dataset contains measurements derived from breast mass digitized images and is used to classify samples into malignant and benign categories.

## Methodology

The project follows a sequential experimental workflow.

### 1. Data Inspection

The dataset is examined to understand its structure, feature distributions, class balance, and general characteristics before model training.

### 2. Baseline Classification

A Support Vector Machine (SVM) classifier is evaluated using the complete feature set to establish a baseline performance.

### 3. Baseline Feature Selection

Conventional feature-selection approaches are applied to evaluate the effect of reducing the feature space before classification.

### 4. Binary White Shark Optimizer

The Binary White Shark Optimizer is used to search for feature subsets represented by binary solutions.

Each solution represents a feature subset:

- `1` — feature selected
- `0` — feature excluded

The optimizer evaluates candidate solutions using a fitness function that balances classification error and the number of selected features.

### Objective Function

The optimization objective is defined as:

\[
J(S)=\alpha E(S)+\beta\frac{|S|}{d}
\]

Where:

- \(S\) is the selected feature subset.
- \(E(S)\) is the classification error associated with the selected subset.
- \(|S|\) is the number of selected features.
- \(d\) is the total number of available features.
- \(\alpha\) controls the importance of classification error.
- \(\beta\) controls the feature-selection penalty.

The objective encourages solutions that achieve low classification error while selecting fewer features.

### 5. Evaluation

The selected feature subset is evaluated using an SVM classifier and compared with the baseline model trained on all features.

The evaluation includes:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- Number of selected features

## Project Structure

```text
wso-breast-cancer/
│
├── article/
│   └── review_article.pdf
│
├── notebooks/
│   ├── 01_data_inspection.ipynb
│   ├── 02_baseline_svm.ipynb
│   ├── 03_feature_selection_baselines.ipynb
│   └── 04_binary_wso_final.ipynb
│
├── results/
│   ├── figures/
│   ├── logs/
│   └── tables/
│
├── LICENSE
├── README.md
└── requirements.txt
````

| Directory / File   | Description                                                     |
| ------------------ | --------------------------------------------------------------- |
| `article/`         | Research reference material                                     |
| `notebooks/`       | Data inspection, experiments, baselines, and WSO implementation |
| `results/figures/` | Experimental visualizations                                     |
| `results/logs/`    | Optimization and experiment logs                                |
| `results/tables/`  | Metrics and tabular results                                     |
| `requirements.txt` | Python dependencies                                             |

## **Installation**

### **Requirements**

- Python 3.10+
- pip
- Jupyter Notebook

### **Clone the Repository**

```
git clone https://github.com/MohsenRahbar/wso-breast-cancer.git
cd wso-breast-cancer
```

### **Create a Virtual Environment**

```
python -m venv .venv
```

Activate the environment:

**Linux / macOS**

```
source .venv/bin/activate
```

**Windows**

```
.venv\Scripts\activate
```

### **Install Dependencies**

```
pip install -r requirements.txt
```

### **Start Jupyter Notebook**

```
jupyter notebook
```

Open the notebooks directory and execute the notebooks in the order listed below.

## **Usage**

The experiments are organized into separate notebooks to make the workflow easier to follow and reproduce.

| Notebook                               | Description                                             |
| -------------------------------------- | ------------------------------------------------------- |
| `01_data_inspection.ipynb`             | Dataset inspection and exploratory analysis             |
| `02_baseline_svm.ipynb`                | Baseline classification using all available features    |
| `03_feature_selection_baselines.ipynb` | Evaluation of baseline feature-selection approaches     |
| `04_binary_wso_final.ipynb`            | Binary WSO optimization and selected-feature evaluation |

For reproducibility, execute the notebooks sequentially, beginning with data inspection and ending with the WSO experiment.

## **Results**

The following results represent the current experimental run using a held-out test set.

### **Model Comparison**

| Metric            | Baseline SVM (30 Features) | WSO + SVM (17 Features) |
| ----------------- | -------------------------- | ----------------------- |
| Accuracy          | 0.9737                     | 0.9825                  |
| Precision         | 1.0000                     | 1.0000                  |
| Recall            | 0.9286                     | 0.9524                  |
| F1-score          | 0.9630                     | 0.9756                  |
| Selected Features | 30                         | 17                      |

### **Confusion Matrices**

**Baseline SVM**

```
[[72,  0],
 [ 3, 39]]
```

**WSO + SVM**

```
[[72,  0],
 [ 2, 40]]
```

The WSO-based feature-selection experiment reduced the feature set from 30 to 17 features while producing better metrics in the current test run.

These results are preliminary and should not be interpreted as definitive evidence of generalization improvement. More extensive experiments with repeated runs, cross-validation, and statistical analysis are required.

## **Results and Visualization**

The `results/` directory is intended to contain generated experimental outputs, including:

- Performance comparison tables
- Feature-selection results
- Optimization logs
- Convergence plots
- Confusion matrices
- Other experiment-specific visualizations

Results should be generated from actual experiment executions rather than manually populated with assumed values.

## **Limitations**

- The current evaluation is based on a single experimental split.
- Metaheuristic optimization can be sensitive to random initialization and parameter settings.
- The current implementation is experimental and should not be considered a verified reproduction of every detail of the original WSO algorithm.
- The observed performance differences require further validation through repeated experiments and more robust evaluation procedures.
- The dataset is relatively small and does not represent the full complexity of real-world clinical environments.

## **Future Work**

Potential directions for further development include:

- Repeated stratified cross-validation
- Multiple independent WSO runs
- Statistical significance testing
- Parameter sensitivity analysis
- Comparison with additional metaheuristic feature-selection algorithms
- Improved optimization stability
- Detailed convergence analysis
- More robust feature-subset evaluation

## **References**

- Breast Cancer Wisconsin Diagnostic dataset — scikit-learn
- White Shark Optimizer (WSO) research reference — available in `article/`

**Disclaimer:** This project is intended for educational and research purposes only. It is not a medical diagnostic system and should not be used for clinical decision-making.
