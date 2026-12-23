
# Adaptive Learning-Based Mutation Prioritization (ALMP)

### Machine Learning for Predictive Mutant Prioritization in Software Testing

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

## Overview

Adaptive Learning-Based Mutation Prioritization (ALMP) is an applied machine learning research prototype that investigates predictive mutant selection in resource-constrained software testing.

The framework uses a Random Forest classifier to estimate mutant kill probabilities and establish a predictive ranking for candidate selection.

A controlled simulation compares machine learning-based prioritization against random selection under equivalent resource constraints.

## Research Motivation

Mutation testing evaluates the effectiveness of software test suites by introducing controlled modifications into source code. However, evaluating large numbers of software mutants can introduce substantial computational overhead.

In large language model (LLM)-assisted software testing, these demands may also involve inference costs and token consumption.

ALMP investigates whether predictive modeling can identify promising software mutants before computational resources are allocated to test generation.

## Research Objectives

- Develop feature-based representations of software mutants.
- Estimate mutant kill probabilities using supervised machine learning.
- Establish a probability-based mutant prioritization strategy.
- Compare predictive selection against random selection.
- Evaluate simulated testing effectiveness under equivalent resource constraints.
- Investigate model behavior through feature importance analysis.

## System Architecture

```text
                 Software Mutant Dataset
                           |
              Feature Engineering & Preprocessing
                           |
           +---------------+---------------+
           |                               |
  Random Forest Classifier          Random Selection
           |                               |
  Kill Probability Estimation              |
           |                               |
  Top-K Mutant Selection            Baseline Selection
           |                               |
           +---------------+---------------+
                           |
              Simulation-Based Evaluation
                           |
                 Performance Comparison
```

The workflow consists of feature preprocessing, predictive modeling, mutant ranking, baseline selection, and comparative experimental evaluation.

## Research Methodology

### 1. Feature Representation

Each software mutant is represented using three primary characteristics.

| Feature | Data Type | Description |
|---|---|---|
| Mutation Type | Categorical | Category of source code modification |
| Cyclomatic Complexity | Numerical | Structural complexity of the associated code |
| Estimated Execution Cost | Numerical | Estimated computational requirement |

Categorical variables are transformed using one-hot encoding before model training.

### 2. Predictive Modeling

A Random Forest classifier estimates the probability of an individual software mutant being killed.

The predicted probabilities serve as ranking scores for candidate selection.

### 3. Mutant Prioritization

The framework evaluates two selection strategies:

- **ALMP:** Probability-based selection of the Top-K ranked mutants.
- **Random Baseline:** Random selection of mutants under the same selection budget.

### 4. Experimental Evaluation

Both strategies are evaluated using an equivalent synthetic candidate pool and simulated resource budget.

The evaluation considers:

- Number of simulated mutants killed.
- Simulated mutation score.
- Simulated token consumption.
- Comparative selection effectiveness.

## Experimental Results

The experimental benchmark contains 200 synthetic software mutants. Each strategy selects 100 mutants under identical simulated resource constraints.

| Evaluation Metric | ALMP | Random Baseline |
|---|---:|---:|
| Candidate Pool | 200 | 200 |
| Selected Mutants | 100 | 100 |
| Simulated Mutants Killed | **33** | 23 |
| Simulated Mutation Score | **33%** | 23% |
| Simulated Token Consumption | 10,000 | 10,000 |

### Results Interpretation

The predictive prioritization strategy achieved a **10-percentage-point improvement** in simulated mutation score compared with random selection.

This improvement was observed under the same simulated token budget.

The findings support further investigation of machine learning-based mutant prioritization as a resource allocation strategy in software testing.

However, these preliminary results do not establish statistically significant improvements, actual LLM cost reductions, or production-level mutation testing effectiveness.

## Model Interpretability

Random Forest feature importance analysis examines the contribution of individual mutant characteristics to the predictive model.

<p align="center">
  <img src="results/feature_importance_analysis.png" alt="Random Forest feature importance analysis" width="750">
</p>

<p align="center">
  <em>Figure 1. Feature importance analysis for the ALMP predictive model.</em>
</p>

Feature importance provides insight into model behavior but does not establish causal relationships between mutant characteristics and actual testing outcomes.

## Research Contributions

- Feature-based representation of software mutants for predictive analysis.
- Random Forest-based estimation of mutant kill probabilities.
- Probability-driven candidate ranking and prioritization.
- Comparative experimental evaluation against random selection.
- Simulation-based assessment under fixed resource constraints.
- Exploratory model interpretability through feature importance analysis.

## Technical Implementation

| Component | Technology |
|---|---|
| Programming Language | Python |
| Machine Learning | Scikit-learn |
| Classification Algorithm | Random Forest |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Software Analysis Libraries | Lizard, Mutmut |
| Token Analysis Library | Tiktoken |
| Experimental Environment | Jupyter Notebook |
| Version Control | Git, GitHub |

## Repository Structure

```text
Adaptive-Learning-Based-Mutation-Prioritization--ALMP/
│
├── results/
│   └── feature_importance_analysis.png
│
├── ALMP_Framework.ipynb
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

## Installation and Reproduction

### 1. Clone the Repository

```bash
git clone https://github.com/kalina0817/Adaptive-Learning-Based-Mutation-Prioritization--ALMP.git
cd Adaptive-Learning-Based-Mutation-Prioritization--ALMP
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch the Experimental Notebook

```bash
jupyter notebook ALMP_Framework.ipynb
```

Execute the notebook cells sequentially to reproduce the feature preprocessing, model training, predictive ranking, and simulation-based evaluation workflow.

## Threats to Validity

| Validity Dimension | Research Limitation |
|---|---|
| Internal Validity | Experimental outcomes are generated through simulation rather than actual mutation test execution. |
| External Validity | The framework has not been evaluated across independent production repositories. |
| Construct Validity | Simulated mutation scores and token consumption serve as experimental proxies. |
| Statistical Validity | Repeated trials, uncertainty estimates, and statistical significance testing remain necessary. |

The current implementation is an exploratory research prototype rather than a production-ready mutation testing system.

## Future Research Directions

- Integrate live LLM-assisted test generation.
- Evaluate the framework using actual mutation testing outcomes.
- Implement adaptive model retraining using execution feedback.
- Compare Random Forest with alternative machine learning algorithms.
- Benchmark performance across independent software repositories.
- Measure actual execution costs and token consumption.
- Conduct repeated experiments and statistical significance testing.

## Research Areas

- Artificial Intelligence
- Applied Machine Learning
- Software Engineering
- Intelligent Software Testing
- Mutation Testing
- Predictive Modeling
- Model Interpretability
- Resource-Aware Software Testing

## Project Notebook

[Explore the complete research implementation](ALMP_Framework.ipynb)

## License

This project is distributed under the [MIT License](LICENSE).

## Author

**Kalkidan Debassu**

M.S. in Computer Science  
University of the District of Columbia

[GitHub](https://github.com/kalina0817) | [LinkedIn](https://www.linkedin.com/in/kalkidandebassu/)

