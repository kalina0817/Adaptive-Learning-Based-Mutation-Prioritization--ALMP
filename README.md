
# Adaptive Learning-Based Mutation Prioritization (ALMP)

## Overview

ALMP is a machine learning research prototype that investigates intelligent mutant prioritization for LLM-assisted software testing.

The framework uses a Random Forest classifier to estimate mutant kill potential and prioritize candidates for test generation. Its objective is to explore more effective allocation of computational resources in mutation testing workflows.

## Key Features

- Automated feature extraction
- Random Forest classification
- Probability-based mutant ranking
- Simulated adaptive feedback loop
- Simulated LLM token usage analysis
- Top-K versus random selection benchmarking
- Feature importance analysis
- Performance visualization

## System Architecture

```mermaid
flowchart TD
    A[Program Mutants] --> B[Feature Extraction]
    B --> C[Random Forest Classifier]
    C --> D[Mutant Prioritization]
    D --> E[Simulated LLM Test Generation]
    E --> F[Simulated Mutation Testing]
    F --> G[Feedback and Performance Analysis]
```

## Feature Engineering

The prioritization model uses:

- Mutation type
- Cyclomatic complexity
- Estimated execution cost

Categorical features are encoded using one-hot encoding.

## Experimental Results

The saved notebook contains a synthetic benchmark using a pool of 200 mutants.

| Metric | ALMP Top-K | Random Selection |
|---|---:|---:|
| Mutants processed | 100 | 100 |
| Simulated mutants killed | 33 | 23 |
| Simulated mutation score | 33% | 23% |
| Simulated tokens | 10,000 | 10,000 |

ALMP achieved a 10-percentage-point higher simulated mutation score under the same selection budget.

These results are simulation-based. They do not establish real-world mutation testing performance or actual LLM cost savings.

## Feature Importance Analysis

![Feature Importance](results/feature_importance_analysis.png)

## Technologies

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Lizard
- Mutmut
- Tiktoken
- Jupyter Notebook

## Installation

Clone the repository:

```bash
git clone https://github.com/kalina0817/Adaptive-Learning-Based-Mutation-Prioritization--ALMP.git
cd Adaptive-Learning-Based-Mutation-Prioritization--ALMP
pip install -r requirements.txt
```

Open `ALMP_Framework.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.

Run the notebook cells to explore the feature extraction, model training, prioritization, and simulation experiments.

## Limitations and Future Work

- Replace synthetic mutation outcomes with actual test execution results.
- Integrate live LLM-based test generation.
- Implement model retraining using mutation testing feedback.
- Evaluate against larger, independent software repositories.
- Measure actual computational costs and token consumption.

## Author

**Kalkidan Debassu**

AI Engineer | Computer Science Graduate

[GitHub Profile](https://github.com/kalina0817)

## License

This project is licensed under the MIT License.
