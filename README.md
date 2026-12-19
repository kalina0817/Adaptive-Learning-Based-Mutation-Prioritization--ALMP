

# Adaptive Learning-Based Mutation Prioritization (ALMP)

A machine learning research framework for intelligent mutant prioritization in LLM-assisted software testing.

## Abstract

Adaptive Learning-Based Mutation Prioritization (ALMP) investigates the application of supervised machine learning to resource-constrained mutation testing.

The framework uses a Random Forest classifier to estimate the probability of killing individual software mutants and prioritize candidates for test generation. A simulation-based experimental workflow evaluates whether predictive prioritization can improve mutation testing effectiveness compared with random selection under an equal computational budget.

## Research Motivation

Mutation testing evaluates software test effectiveness by introducing controlled modifications into source code. However, evaluating numerous mutants can increase computational costs, particularly when large language models are involved in automated test generation.

ALMP explores whether machine learning can identify high-value mutants and support more efficient resource allocation.

## Research Objectives

- Develop a feature-based representation of software mutants.
- Estimate mutant kill potential using supervised machine learning.
- Prioritize mutants through probability-based ranking.
- Compare predictive prioritization with random selection.
- Evaluate simulated mutation scores and token consumption.
- Investigate feature importance and model behavior.

## System Architecture

```mermaid
flowchart TD
    A[Software Mutants] --> B[Feature Extraction]
    B --> C[Feature Preprocessing]
    C --> D[Random Forest Classifier]
    D --> E[Probability-Based Ranking]
    E --> F[Top-K Mutant Selection]
    F --> G[Simulated LLM Test Generation]
    G --> H[Simulated Mutation Testing]
    H --> I[Feedback and Performance Analysis]
```

## Methodology

### Feature Engineering

The model uses three primary mutant attributes:

| Feature | Description |
|---|---|
| Mutation Type | Category of source code modification |
| Cyclomatic Complexity | Structural complexity of the associated code |
| Estimated Execution Cost | Estimated resource requirement for processing the mutant |

Categorical variables are transformed using one-hot encoding.

### Predictive Modeling

A Random Forest classifier estimates the probability of each mutant being killed. These probabilities are used to rank candidates and identify the Top-K mutants for subsequent evaluation.

### Experimental Evaluation

The framework compares two mutant selection strategies:

1. **ALMP Top-K Selection:** Prioritizes mutants according to predicted kill probability.
2. **Random Selection:** Selects mutants without predictive prioritization.

Both strategies operate under an equal simulated token budget.

## Experimental Results

The saved notebook contains a synthetic benchmark consisting of 200 software mutants.

| Evaluation Metric | ALMP Top-K | Random Selection |
|---|---:|---:|
| Mutants Processed | 100 | 100 |
| Simulated Mutants Killed | 33 | 23 |
| Simulated Mutation Score | 33% | 23% |
| Simulated Token Consumption | 10,000 | 10,000 |

The ALMP strategy achieved a **10-percentage-point improvement** in simulated mutation score compared with random selection under identical budget constraints.

These findings provide preliminary simulation-based evidence supporting further investigation of predictive mutant prioritization. They do not establish actual LLM efficiency gains or real-world mutation testing performance.

## Model Interpretability

Random Forest feature importance is used to examine how individual mutant characteristics contribute to the prioritization model.

![Feature Importance Analysis](results/feature_importance_analysis.png)

## Technical Implementation

| Category | Technologies |
|---|---|
| Programming | Python |
| Machine Learning | Scikit-learn, Random Forest |
| Data Processing | NumPy, Pandas |
| Visualization | Matplotlib, Seaborn |
| Software Analysis | Lizard, Mutmut |
| Token Analysis | Tiktoken |
| Experimental Environment | Jupyter Notebook |

## Installation and Reproduction

Clone the repository:

```bash
git clone https://github.com/kalina0817/Adaptive-Learning-Based-Mutation-Prioritization--ALMP.git

cd Adaptive-Learning-Based-Mutation-Prioritization--ALMP

pip install -r requirements.txt
```

Open the experimental notebook:

```bash
jupyter notebook ALMP_Framework.ipynb
```

Execute the notebook cells sequentially to reproduce feature extraction, model training, mutant ranking, and simulation-based evaluation.

## Research Limitations

- Experimental mutation outcomes are synthetic.
- LLM-based test generation and token consumption are simulated.
- Results are limited to the experimental dataset.
- Generalizability to production software repositories has not been established.

## Future Research Directions

- Integration with live LLM-based test generation.
- Evaluation using actual mutation testing outcomes.
- Implementation of adaptive model retraining.
- Benchmarking across independent software repositories.
- Measurement of actual execution costs and LLM token consumption.
- Comparison with alternative machine learning prioritization algorithms.

## Author

**Kalkidan Debassu**

M.S. Computer Science | University of the District of Columbia  
AI Engineering and Applied Machine Learning

[GitHub](https://github.com/kalina0817) |
[LinkedIn](https://www.linkedin.com/in/kalkidandebassu/) |
[Portfolio](https://kalina0817.github.io/Portfolio/)

## License

This project is licensed under the MIT License.
