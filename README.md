# 🧠 DefectIQ – Explainable Multi-Objective Software Defect Prediction System

An intelligent, explainable machine learning framework for software defect prediction using metaheuristic feature selection, multi-objective optimization, and SHAP-based explainable AI.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python" />
  <img src="https://img.shields.io/badge/Machine%20Learning-Scikit--learn-orange" />
  <img src="https://img.shields.io/badge/Optimization-NSGA--II%20%7C%20GA%20%7C%20BPSO-purple" />
  <img src="https://img.shields.io/badge/Explainable%20AI-SHAP-green" />
  <img src="https://img.shields.io/badge/Interface-Streamlit-red?logo=streamlit" />
</p>

---

## 📌 Project Overview

Software defect prediction plays an important role in improving software quality and reducing software maintenance costs. Identifying defect-prone modules before software deployment enables developers and testing teams to allocate resources more effectively.

**DefectIQ** is a machine learning-based software defect prediction system that combines multi-objective metaheuristic optimization with explainable artificial intelligence.

The system uses software metrics from benchmark defect datasets to identify potentially defective software modules. It employs Genetic Algorithm (GA), Binary Particle Swarm Optimization (BPSO), and Non-dominated Sorting Genetic Algorithm II (NSGA-II) to select relevant features while balancing predictive performance, feature reduction, and computational efficiency.

Additionally, SHAP-based explanations provide insights into the factors influencing model predictions.

The project provides an interactive Streamlit dashboard for dataset analysis, model evaluation, optimization visualization, defect prediction, and explainability.

## 🎯 Project Objectives

- Develop an intelligent machine learning framework for software defect prediction.
- Implement metaheuristic algorithms for optimized feature selection.
- Apply multi-objective optimization to balance prediction quality, feature reduction, and execution time.
- Compare different optimization algorithms and machine learning classifiers.
- Improve prediction interpretability using SHAP.
- Provide an interactive dashboard for software defect analysis and visualization.
- Maintain experiment results for reproducibility and comparison.

## 🏗️ System Architecture

The overall workflow of DefectIQ consists of the following stages:

```text
          Software Defect Datasets
                    |
                    v
           Dataset Preprocessing
                    |
                    v
          Data Cleaning & Scaling
                    |
                    v
        Class Imbalance Handling
             (SMOTE / ADASYN)
                    |
                    v
          Feature Selection Engine
                    |
          +---------+---------+
          |         |         |
          v         v         v
          GA       BPSO     NSGA-II
          |         |         |
          +---------+---------+
                    |
                    v
         Multi-Objective Optimization
                    |
                    v
              Pareto Front
                    |
                    v
           Feature Subset Selection
                    |
                    v
          Machine Learning Models
                    |
          +---------+---------+
          |         |         |
          v         v         v
          LR        DT        RF
          SVM       GB
                    |
                    v
          Defect Prediction Results
                    |
                    v
              SHAP Analysis
                    |
                    v
          Explainable Predictions
                    |
                    v
           Streamlit Dashboard
```

## ⚙️ Key Features

### 1. Dataset Management

- Support for benchmark software defect datasets.
- Upload custom CSV datasets.
- Dataset validation and preprocessing.
- Missing-value handling.
- Duplicate record removal.
- Feature scaling and transformation.

### 2. Data Preprocessing

The system performs preprocessing operations to improve data quality:

- Missing-value imputation.
- Duplicate removal.
- Feature normalization/scaling.
- Class imbalance handling using SMOTE and ADASYN.
- Training and testing data preparation.

### 3. Metaheuristic Feature Selection

DefectIQ implements three optimization algorithms:

| Algorithm | Description |
|---|---|
| Genetic Algorithm (GA) | Uses selection, crossover, and mutation to identify useful feature subsets. |
| Binary Particle Swarm Optimization (BPSO) | Uses binary particle positions and swarm-based search for feature selection. |
| NSGA-II | Uses non-dominated sorting and crowding distance for multi-objective feature optimization. |

### 4. Multi-Objective Optimization

The optimization framework considers three objectives:

**Objective 1: Prediction Error**

Minimizes classification error using a selected evaluation metric.

\[
f_1(x)=1-\text{Metric}(x)
\]

**Objective 2: Feature Reduction**

Minimizes the proportion of selected features.

\[
f_2(x)=\frac{\text{Selected Features}}{\text{Total Features}}
\]

**Objective 3: Computational Cost**

Minimizes feature evaluation or model execution latency.

The objective functions are minimized to identify an effective trade-off between prediction performance, feature complexity, and computational efficiency.

The system visualizes Pareto-optimal solutions and supports knee-point selection.

### 5. Machine Learning Models

The system uses five classification algorithms:

| Model | Purpose |
|---|---|
| Logistic Regression | Baseline linear classification |
| Decision Tree | Rule-based classification |
| Random Forest | Ensemble-based classification |
| Support Vector Machine | Margin-based classification |
| Gradient Boosting | Sequential ensemble learning |

### 6. Explainable Artificial Intelligence

DefectIQ integrates SHAP (SHapley Additive exPlanations) to improve model interpretability.

It provides:

- Global feature importance.
- Local prediction explanations.
- Feature contribution analysis.
- SHAP summary visualizations.
- Explanation of individual defect predictions.

This helps users understand which software metrics influence the model's predictions.

### 7. Interactive Dashboard

The Streamlit dashboard provides an interactive environment for:

- Dataset exploration.
- Preprocessing.
- Feature optimization.
- Pareto-front visualization.
- Classifier performance comparison.
- Defect prediction.
- SHAP explainability.
- Experiment history.

## 📊 Supported Datasets

The project is designed to work with benchmark software defect datasets from the following collections:

| Dataset Collection | Datasets |
|---|---|
| PROMISE | PC1, PC3, PC4, KC1, KC2, CM1, MW1, MC2 |
| AEEEM | EQ, JDT, LC, ML, PDE |
| ReLink | Apache, Safe, ZXing |
| MORPH | AR1, AR3, AR4, AR5, AR6 |

**Total: 18 benchmark datasets**, as configured in the project.

Dataset availability and schema compatibility depend on the configured dataset sources.

## 📈 Evaluation Metrics

The project uses classification and optimization metrics to evaluate model performance.

**Classification metrics:**
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Matthews Correlation Coefficient (MCC)
- Confusion Matrix

**Optimization metrics:**
- Feature reduction ratio.
- Execution time.
- Pareto-front analysis.
- Hypervolume (where implemented).
- Other optimization performance measures supported by the implementation.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Optimization | GA, BPSO, NSGA-II |
| Explainable AI | SHAP |
| Imbalanced Learning | Imbalanced-learn |
| Visualization | Plotly, Matplotlib |
| Web Framework | Streamlit |
| Database | SQLite |

## 📂 Project Structure

```text
DefectIQ/
│
├── app.py
│
├── pages/
│   ├── overview.py
│   ├── datasets.py
│   ├── preprocessing.py
│   ├── optimization.py
│   ├── model_comparison.py
│   ├── prediction.py
│   └── explainability.py
│
├── algorithms/
│   ├── genetic_algorithm.py
│   ├── bpso.py
│   └── nsga2.py
│
├── models/
│   ├── logistic_regression.py
│   ├── decision_tree.py
│   ├── random_forest.py
│   ├── svm.py
│   └── gradient_boosting.py
│
├── datasets/
│   ├── promise/
│   ├── aeeem/
│   ├── relink/
│   └── morph/
│
├── utils/
│   ├── preprocessing.py
│   ├── metrics.py
│   └── visualization.py
│
├── requirements.txt
├── README.md
└── .gitignore
```

*Note: The structure above illustrates the intended organization. Adjust folder and filename references to match the actual repository.*

## 🚀 Installation and Setup

### Prerequisites

- Python 3.10 or higher.
- Git.
- pip package manager.

### Step 1: Clone the Repository

```bash
git clone https://github.com/sneha12jyoti/EXPLAINABLE-METAHEURISTIC-MULTIOBJECTIVE-SOFTWARE-DEFECT-PREDICTION-SYSTEM.git
```

### Step 2: Navigate to the Project Directory

```bash
cd EXPLAINABLE-METAHEURISTIC-MULTIOBJECTIVE-SOFTWARE-DEFECT-PREDICTION-SYSTEM
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Run the Application

```bash
streamlit run app.py
```

The application will be available at:

```text
http://localhost:8501
```

## 🌐 Live Application

Explore the deployed DefectIQ application:

**[Launch DefectIQ – Streamlit Application](https://kb6zg7tec56frd6dtoprcg.streamlit.app/)**

## 📸 Application Screenshots

Add screenshots of the actual running application to showcase its features.

Recommended screenshots:

1. Main dashboard.
2. Dataset selection and profiling.
3. Data preprocessing.
4. GA, BPSO and NSGA-II comparison.
5. Pareto-front visualization.
6. Classifier performance comparison.
7. Confusion matrix.
8. SHAP global feature importance.
9. Individual prediction explanation.

Example Markdown:

```markdown
![DefectIQ Dashboard](docs/screenshots/dashboard.png)
```

## 🧪 Testing and Validation

The system includes testing for important components such as:

- Dataset loading and validation.
- Data preprocessing.
- Optimization algorithms.
- Feature selection.
- Machine learning classification.
- Prediction functionality.
- Explainability.
- Experiment management.

Run the test suite using the project's configured testing command.

## 🔬 Research Significance

DefectIQ explores the combination of multi-objective metaheuristic optimization and explainable machine learning for software defect prediction.

The framework aims to address three important challenges:

1. **Prediction performance:** Identifying potentially defective software modules.
2. **Feature complexity:** Selecting a smaller and more relevant subset of software metrics.
3. **Interpretability:** Understanding the factors influencing defect predictions.

By combining optimization algorithms, machine learning classifiers, and SHAP explanations, the project provides an integrated environment for studying software defect prediction.

## 🔮 Future Enhancements

Potential extensions of DefectIQ include:

- Automated GitHub repository analysis.
- Static source-code metric extraction.
- Cross-project defect prediction.
- Advanced domain adaptation.
- Risk-based testing prioritization.
- Continuous integration and continuous deployment integration.
- Model drift monitoring.
- Advanced explainability techniques.
- Developer-oriented software quality analytics.

## 👩‍💻 Project Team

**Project Name:** DefectIQ

**Institution:** NIST University, Berhampur

**Program:** B.Tech – Computer Science and Engineering

**Academic Year:** 2026–2027

**Project Members:**
- K Sneha
- Priyanka Mahapatra
- Debasish Sabat
- Binit Mahapatra

## 📚 Project Links

- **GitHub Repository:** [DefectIQ Source Code](https://github.com/sneha12jyoti/EXPLAINABLE-METAHEURISTIC-MULTIOBJECTIVE-SOFTWARE-DEFECT-PREDICTION-SYSTEM)
- **Live Application:** [DefectIQ Dashboard](https://kb6zg7tec56frd6dtoprcg.streamlit.app/)

## 📄 License

This project is developed for academic and educational purposes. A formal open-source license can be added after confirming the licensing terms for the project and its third-party dependencies.

---

<p align="center">
  **DefectIQ – Making Software Defect Prediction Smarter, More Efficient, and Explainable.**
</p>
