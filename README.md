# Adaptive Learning-Based Mutation Prioritization (ALMP)

**A Machine Learning Framework for Predictive Mutant Prioritization in LLM-Assisted Software Testing**

## Abstract

Adaptive Learning-Based Mutation Prioritization (ALMP) is a research prototype investigating the application of supervised machine learning to resource-constrained mutation testing.

The framework employs a Random Forest classifier to estimate mutant kill probabilities and establish a predictive ranking for test generation. A controlled simulation compares probability-based mutant selection against random selection under identical simulated token budgets.

The research examines the potential of machine learning to improve mutant selection effectiveness and inform resource allocation in LLM-assisted software testing workflows.

## Research Motivation

Mutation testing assesses the effectiveness of software test suites by introducing controlled modifications into source code. Despite its effectiveness, processing large numbers of mutants can impose substantial computational demands.

In LLM-assisted software testing, these demands may include additional inference costs and token consumption. ALMP investigates whether predictive modeling can identify higher-value mutants before allocating resources to test generation.

## Research Objectives

- Develop a feature-based representation of software mutants.
- Estimate mutant kill probabilities using supervised learning.
- Establish a probability-based mutant prioritization strategy.
- Compare predictive selection against a random baseline.
- Evaluate simulated mutation testing effectiveness under equal budget constraints.
- Investigate model behavior through feature importance analysis.
## System Architecture

## System Architecture

![ALMP System Architecture](https://quickchart.io/graphviz?format=png&graph=digraph%7Bnode%5Bshape=box,style=%22rounded,filled%22,fillcolor=%22%23E8EEF7%22,color=%22%23173451%22,fontname=Arial%5D;A%5Blabel=%22Software%20Mutant%20Pool%22%5D;B%5Blabel=%22Feature%20Engineering%22%5D;C%5Blabel=%22Random%20Forest%20Classifier%22%5D;D%5Blabel=%22Probability-Based%20Ranking%22%5D;E%5Blabel=%22Top-K%20Selection%22%5D;F%5Blabel=%22Random%20Selection%20Baseline%22%5D;G%5Blabel=%22Simulated%20LLM%20Test%20Generation%22%5D;H%5Blabel=%22Simulated%20Mutation%20Testing%22%5D;I%5Blabel=%22Comparative%20Performance%20Evaluation%22%5D;A-%3EB-%3EC-%3ED-%3EE-%3EG-%3EH-%3EI;A-%3EF-%3EG;%7D)

*Figure 1. ALMP system architecture and comparative experimental evaluation workflow.*


## Research Methodology

### Feature Representation

Each software mutant is represented using three primary attributes:

| Feature | Type | Description |
|---|---|---|
| Mutation Type | Categorical | Category of source code modification |
| Cyclomatic Complexity | Numerical | Structural complexity of the associated code |
| Estimated Execution Cost | Numerical | Estimated computational requirement for processing the mutant |

Categorical attributes are transformed using one-hot encoding before model training.

### Predictive Model

The framework employs a Random Forest classifier to estimate the probability that an individual software mutant will be killed.

The predicted probabilities serve as ranking scores for candidate selection. Mutants with higher estimated kill probabilities receive higher prioritization.

### Mutant Prioritization

The predictive ranking strategy selects the Top-K mutants from the available candidate pool.

A random selection strategy serves as the experimental baseline, allowing the effectiveness of predictive prioritization to be evaluated under equivalent simulated resource constraints.

### Experimental Design

The experimental workflow evaluates:

- ALMP probability-based mutant selection.
- Random mutant selection.
- Simulated mutation testing outcomes.
- Simulated LLM token consumption.
- Comparative performance under an equal selection budget.

## Experimental Results

The saved experimental notebook contains a synthetic benchmark comprising 200 software mutants. Each selection strategy processes 100 mutants under an identical simulated token budget.

| Evaluation Metric | ALMP Top-K | Random Baseline |
|---|---:|---:|
| Candidate Pool | 200 | 200 |
| Selected Mutants | 100 | 100 |
| Simulated Mutants Killed | 33 | 23 |
| Simulated Mutation Score | 33% | 23% |
| Simulated Token Consumption | 10,000 | 10,000 |

### Results Interpretation

The ALMP prioritization strategy achieved a **10-percentage-point improvement** in simulated mutation score compared with random selection.

The results suggest that predictive mutant ranking warrants further investigation as a resource allocation strategy for mutation testing.

However, the experimental findings are limited to synthetic data and simulated outcomes. They do not establish statistically significant improvements, actual LLM cost reductions, or production-level mutation testing effectiveness.

## Model Interpretability

Random Forest feature importance analysis is used to investigate the contribution of individual mutant attributes to the predictive model.

![Random Forest Feature Importance Analysis](results/feature_importance_analysis.png)

*Figure 2. Feature importance analysis for the mutant prioritization model.*

Feature importance provides insight into model behavior but does not establish causal relationships between mutant characteristics and actual mutation testing outcomes.

## Research Contributions

- A feature-based representation of software mutants for predictive prioritization.
- A Random Forest-based approach to estimating mutant kill potential.
- A probability-driven mutant selection methodology.
- A simulation-based comparative evaluation against random selection.
- An exploratory analysis of mutant characteristics through model interpretability.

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

### Clone the Repository

```bash
git clone https://github.com/kalina0817/Adaptive-Learning-Based-Mutation-Prioritization--ALMP.git

cd Adaptive-Learning-Based-Mutation-Prioritization--ALMP
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch the Experimental Notebook

```bash
jupyter notebook ALMP_Framework.ipynb
```

Execute the notebook cells sequentially to explore feature preprocessing, model training, predictive ranking, and simulation-based evaluation.

## Threats to Validity and Research Limitations

### Internal Validity

The experimental workflow relies on synthetic mutation outcomes rather than independently observed test execution results.

### External Validity

The framework has not been evaluated across independent production software repositories. Its generalizability remains unestablished.

### Construct Validity

Simulated mutation scores and token consumption serve as experimental proxies rather than measurements of actual mutation testing effectiveness or LLM inference costs.

### Statistical Validity

The reported benchmark represents a preliminary experimental comparison. Repeated trials, uncertainty estimates, and statistical significance testing are necessary before drawing broader conclusions.

## Future Research Directions

- Integrate live LLM-based test generation.
- Evaluate the framework using actual mutation testing outcomes.
- Implement adaptive model retraining using execution feedback.
- Benchmark performance across independent software repositories.
- Measure actual execution costs and LLM token consumption.
- Compare Random Forest with alternative machine learning algorithms.
- Conduct repeated experiments and statistical significance testing.

## Research Areas

Machine Learning · Software Engineering · Mutation Testing · Automated Software Testing · Large Language Models · Predictive Modeling · Model Interpretability

## Author

**Kalkidan Debassu**

Master of Science in Computer Science  
University of the District of Columbia  
Washington, DC, United States

AI Engineering | Applied Machine Learning | Software Engineering

[GitHub](https://github.com/kalina0817) |
[LinkedIn](https://www.linkedin.com/in/kalkidandebassu/) |
[Portfolio](https://kalina0817.github.io/Portfolio/)

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

