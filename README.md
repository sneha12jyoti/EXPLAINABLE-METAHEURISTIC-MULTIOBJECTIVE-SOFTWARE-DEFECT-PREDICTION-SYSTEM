# 🧠 DefectIQ – Explainable Multi-Objective Metaheuristic Optimization for Software Defect Prediction

\<p align="center">   \<strong>An intelligent and explainable machine learning framework for predicting defect-prone software modules.\</strong> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.11-blue?logo=python](https://img.shields.io/badge/Python-3.11-blue?logo=python)" alt="Python"/>   \<img src="[https://img.shields.io/badge/Framework-Streamlit-red?logo=streamlit](https://img.shields.io/badge/Framework-Streamlit-red?logo=streamlit)" alt="Streamlit"/>   \<img src="[https://img.shields.io/badge/ML-Scikit--learn-orange](https://img.shields.io/badge/ML-Scikit--learn-orange)" alt="Scikit-learn"/>   \<img src="[https://img.shields.io/badge/Optimization-GA%20%7C%20BPSO%20%7C%20NSGA--II-purple](https://img.shields.io/badge/Optimization-GA%20%7C%20BPSO%20%7C%20NSGA--II-purple)" alt="Optimization"/>   \<img src="[https://img.shields.io/badge/XAI-SHAP-green](https://img.shields.io/badge/XAI-SHAP-green)" alt="SHAP"/>   \<img src="[https://img.shields.io/badge/License-MIT-yellow](https://img.shields.io/badge/License-MIT-yellow)" alt="MIT License"/> \</p>

---

## 📌 Overview

Software Defect Prediction (SDP) is an important area of software engineering that helps identify potentially defective software modules before deployment. Early identification of defect-prone modules allows developers and testing teams to prioritize testing activities and improve software quality.

**DefectIQ** is an explainable machine learning-based software defect prediction platform that combines metaheuristic feature selection, multi-objective optimization, machine learning classification, and Explainable Artificial Intelligence (XAI).

The framework uses software metrics from established benchmark defect datasets to train machine learning models and predict whether software modules are likely to be defective.

It incorporates three search-based optimization approaches:

- **Genetic Algorithm (GA)**
- **Binary Particle Swarm Optimization (BPSO)**
- **Non-dominated Sorting Genetic Algorithm II (NSGA-II)**

The multi-objective optimization framework focuses on balancing predictive performance, feature subset size, and computational evaluation latency. SHAP-based explanations help users understand the influence of individual software metrics on model predictions.

DefectIQ provides an interactive Streamlit dashboard for dataset exploration, preprocessing, optimization, model evaluation, defect prediction, explainability, and experiment tracking.

## 🎯 Project Objectives

- Develop a machine learning framework for software defect prediction.
- Apply metaheuristic algorithms to identify relevant software metrics.
- Explore trade-offs between prediction quality, feature reduction, and computational cost.
- Compare multiple machine learning classifiers.
- Improve prediction transparency using SHAP-based explainability.
- Visualize optimization results through Pareto-front analysis.
- Provide an interactive dashboard for software defect analysis.
- Maintain experiment information for comparison and analysis.

## 🏗️ System Architecture

```text
             Software Defect Datasets
          PROMISE | AEEEM | ReLink | MORPH
                         |
                         v
               Dataset Loading
                         |
                         v
              Data Preprocessing
          Imputation | Scaling | Resampling
                         |
                         v
              Feature Selection
                         |
           +-------------+-------------+
           |             |             |
           v             v             v
           GA           BPSO         NSGA-II
           |             |             |
           +-------------+-------------+
                         |
                         v
            Multi-Objective Optimization
                         |
                         v
                   Pareto Front
                         |
                         v
                Feature Subset
                         |
                         v
              Machine Learning Models
                         |
        +----------------+----------------+
        |                |                |
        v                v                v
       LR                DT               RF
       SVM               GBDT
                         |
                         v
                Defect Prediction
                         |
                         v
                  SHAP Analysis
                         |
                         v
              Explainable Predictions
                         |
                         v
               Streamlit Dashboard
                         |
                         v
             SQLite Experiment History
```

## ⚙️ Key Features

### 1. Dataset Management

- Benchmark software defect dataset support.
- Custom CSV dataset upload.
- Dataset loading and validation.
- Target-column identification and label preparation.
- Dataset profiling and class-distribution visualization.

### 2. Data Preprocessing

The preprocessing pipeline includes:

- Missing-value imputation.
- Duplicate record handling.
- Feature scaling and normalization.
- Class imbalance handling using SMOTE and ADASYN.
- Training and testing data preparation.

Preprocessing operations are designed to avoid information leakage by fitting transformations and resampling operations on training data rather than the held-out test data.

### 3. Metaheuristic Feature Selection

DefectIQ incorporates three optimization approaches:

| Algorithm                                 | Description                                                                                               |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Genetic Algorithm (GA)                    | Uses selection, crossover, and mutation to search for useful feature subsets.                             |
| Binary Particle Swarm Optimization (BPSO) | Uses binary particle positions and swarm-based search for feature selection.                              |
| NSGA-II                                   | Uses non-dominated sorting and crowding distance to explore multiple conflicting optimization objectives. |

### 4. Multi-Objective Optimization

The NSGA-II feature selection framework considers three minimization objectives.

**Objective 1: Predictive Error**

[
f_1(x)=1-\text{Metric}(x)
]

The selected predictive metric may include F1-score, MCC, or ROC-AUC.

**Objective 2: Feature Subset Ratio**

[
f_2(x)=\frac{\text{Number of Selected Features}}
{\text{Total Number of Features}}
]

**Objective 3: Computational Evaluation Latency**

[
f_3(x)=t\_{\text{evaluation}}(x)
]

The objective functions are evaluated together to identify trade-offs between prediction quality, feature complexity, and computational cost.

**Pareto-front analysis** helps visualize non-dominated feature subsets. A knee-point solution can be selected as a compromise between the optimization objectives.

### 5. Machine Learning Models

The classification module includes five supervised learning algorithms:

| Model                        | Description                                          |
| ---------------------------- | ---------------------------------------------------- |
| Logistic Regression (LR)     | Linear classification baseline.                      |
| Decision Tree (DT)           | Rule-based classification.                           |
| Random Forest (RF)           | Ensemble learning using multiple decision trees.     |
| Support Vector Machine (SVM) | Classification using separating decision boundaries. |
| Gradient Boosting (GBDT)     | Sequential ensemble-based classification.            |

### 6. Explainable Artificial Intelligence (XAI)

DefectIQ integrates **SHAP (SHapley Additive exPlanations)** to interpret machine learning predictions.

The explainability module supports:

- Global feature-importance analysis.
- Local prediction explanations.
- SHAP feature-contribution analysis.
- Waterfall-style explanation visualizations.
- Metric-based software refactoring guidance.

SHAP explanations help users understand which input metrics contribute positively or negatively to a model's prediction.

### 7. Defect Prediction

The platform provides prediction functionality for:

- Individual software modules.
- Batch prediction using CSV input.
- Defect-risk analysis.
- Explanation of individual predictions.

### 8. Experiment Tracking

SQLite-based storage is used to maintain experiment information and support comparison of previous runs.

### 9. Interactive Research Dashboard

The Streamlit interface organizes the project into modules for:

- Overview
- Dataset management
- Data preprocessing
- Model training
- Optimization
- Pareto analysis
- Defect prediction
- Explainable AI
- Performance evaluation
- Experiment history
- Settings

## 📊 Benchmark Dataset Collections

The project documentation describes datasets from four benchmark collections.

| Collection | Dataset Names                          |
| ---------- | -------------------------------------- |
| PROMISE    | PC1, PC3, PC4, KC1, KC2, CM1, MW1, MC2 |
| AEEEM      | EQ, JDT, LC, ML, PDE                   |
| ReLink     | Apache, Safe, ZXing                    |
| MORPH      | AR1, AR3, AR4, AR5, AR6                |

Custom CSV datasets are also supported.

*Note: The exact number of available datasets depends on the benchmark files included in the repository. Check the dataset directory before reporting a total.*

## 📈 Evaluation Metrics

### Classification Metrics

- Accuracy
- Precision
- Recall
- Specificity
- F1-score
- ROC-AUC
- Matthews Correlation Coefficient (MCC)
- Cohen's Kappa
- Confusion Matrix

### Optimization Measures

- Predictive error
- Feature subset ratio
- Computational evaluation latency
- Pareto-front analysis
- Knee-point trade-off selection

## 🛠️ Technology Stack

| Category                   | Technologies      |
| -------------------------- | ----------------- |
| Programming Language       | Python            |
| Web Framework              | Streamlit         |
| Data Processing            | NumPy, Pandas     |
| Machine Learning           | Scikit-learn      |
| Imbalanced Learning        | Imbalanced-learn  |
| Metaheuristic Optimization | GA, BPSO, NSGA-II |
| Optimization Libraries     | DEAP, pymoo       |
| Explainable AI             | SHAP              |
| Visualization              | Plotly            |
| Experiment Storage         | SQLite            |
| Model Persistence          | Joblib            |

## 📂 Repository Structure

```text
EXPLAINABLE-METAHEURISTIC-MULTIOBJECTIVE-
SOFTWARE-DEFECT-PREDICTION-SYSTEM/
│
├── .streamlit/
│   └── config.toml
│
├── data/
│   ├── benchmarks/
│   │   ├── promise/
│   │   ├── aeeem/
│   │   ├── relink/
│   │   └── morph/
│   ├── loader.py
│   └── preprocessor.py
│
├── explainability/
│   └── shap_explainer.py
│
├── metaheuristics/
│   ├── ga.py
│   ├── pso.py
│   └── nsga2.py
│
├── models/
│   └── classifier.py
│
├── storage/
│
├── tests/
│
├── ui/
│
├── app.py
├── requirements.txt
├── DOCUMENTATION.md
├── LICENSE
├── run_app.bat
├── .gitignore
└── README.md
```

## 🚀 Installation and Setup

### Prerequisites

- Python 3.11 recommended.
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

**Activate on Windows:**

```bash
venv\Scripts\activate
```

**Activate on Linux/macOS:**

```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Step 5: Run the Application

```bash
streamlit run app.py
```

Open the following address in your browser:

```text
http://localhost:8501
```

Alternatively, Windows users can try the provided launcher:

```bash
run_app.bat
```

## 🧪 Running Tests

The repository contains a `tests/` directory.

To discover and run tests compatible with Python's unittest framework, use:

```bash
python -m unittest discover -s tests
```

If the project uses a different test runner or configured test command, follow the instructions in the relevant test files.

## 🌐 Live Application

Try the deployed DefectIQ application:

\<p align="center">   \<a href="[https://kb6zg7tec56frd6dtoprcg.streamlit.app/](https://kb6zg7tec56frd6dtoprcg.streamlit.app/)">     \<strong>🚀 Launch DefectIQ Dashboard\</strong>   \</a> \</p>

## 📸 Application Screenshots

Screenshots of the actual application can be added here to demonstrate its interface and functionality.

Suggested screenshots:

1. Main dashboard.
2. Dataset selection and profiling.
3. Data preprocessing.
4. Metaheuristic optimization.
5. Pareto-front visualization.
6. Classifier performance comparison.
7. Confusion matrix.
8. SHAP global feature importance.
9. Individual prediction explanation.
10. Experiment history.

For example:

```markdown
![DefectIQ Dashboard](docs/screenshots/dashboard.png)
```

Create the `docs/screenshots/` directory and add the corresponding image before using this example.

## 📖 Project Documentation

For the detailed academic documentation, including:

- Abstract and introduction.
- Literature review.
- Existing and proposed systems.
- Mathematical formulations.
- Algorithmic designs.
- System architecture.
- Implementation details.
- Experimental analysis.

Refer to [`DOCUMENTATION.md`](DOCUMENTATION.md).

## 🔬 Research Significance

DefectIQ explores the integration of metaheuristic optimization and explainable machine learning for software defect prediction.

The project focuses on three important challenges:

1. **Predictive performance:** Identifying potentially defect-prone software modules.
2. **Feature complexity:** Reducing the number of software metrics while maintaining useful predictive performance.
3. **Interpretability:** Explaining the contribution of software metrics to model predictions.

By combining feature selection, machine learning, Pareto analysis, and SHAP explanations, DefectIQ provides an integrated research environment for software defect prediction.

## 🔮 Future Scope

Potential extensions include:

- Automated GitHub repository analysis.
- Static source-code metric extraction.
- Cross-project defect prediction.
- Risk-based testing prioritization.
- CI/CD integration.
- Model drift monitoring.
- Advanced explainability methods.
- Developer-oriented software quality analytics.

These are proposed extensions and are not presented as completed features of the current minor project.

## 👩‍💻 Project Team

**Project:** DefectIQ – Explainable Multi-Objective Metaheuristic Optimization for Software Defect Prediction

**Institution:** NIST University, Berhampur, Odisha

**Program:** B.Tech – Computer Science and Engineering

**Academic Year:** 2026–2027

**Team Members:**

- K Sneha
- Priyanka Mahapatra
- Debasish Sabat
- Binit Mahapatra

## 📜 License

This project is licensed under the MIT License. See the [`LICENSE`](LICENSE) file for details.

## 🔗 Project Links

- **GitHub Repository:** [DefectIQ Source Code](https://github.com/sneha12jyoti/EXPLAINABLE-METAHEURISTIC-MULTIOBJECTIVE-SOFTWARE-DEFECT-PREDICTION-SYSTEM)
- **Live Application:** [DefectIQ Streamlit Dashboard](https://kb6zg7tec56frd6dtoprcg.streamlit.app/)
- **Academic Documentation:** [DOCUMENTATION.md](DOCUMENTATION.md)

---

\<p align="center">
&#x20; \<strong>DefectIQ — Making Software Defect Prediction Smarter, More Efficient, and Explainable.\</strong>
\</p>
