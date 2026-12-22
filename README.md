
# Clinical LLM Safety Evaluation

An experimental framework for evaluating large language model reliability in identifying safety issues within gynecologic postoperative discharge instructions.

## Overview

This project investigates how prompting strategies affect clinical safety classification, error identification, and uncertainty recognition.

The study compares eight prompting strategies using a structured synthetic healthcare dataset and evaluates their performance on a held-out test set.

## Key Results

| Metric | Result |
|---|---:|
| Synthetic clinical cases | 120 |
| Development cases | 24 |
| Held-out test cases | 96 |
| Prompting strategies | 8 |
| Total LLM predictions | 768 |
| Best label accuracy | 96.9% |
| Best category accuracy | 94.8% |
| Best macro F1 | 0.937 |

Few-shot prompting achieved the strongest overall performance. Adding reasoning instructions did not further improve label accuracy.

## Methodology

- Synthetic clinical dataset construction and validation
- Fixed development and held-out test partitions
- Structured JSON output generation
- Prompt strategy benchmarking
- Label and error-category classification
- Confidence and failure-mode analysis
- Contextual embedding extraction and classification

### Prompting Strategies

1. Basic zero-shot
2. Structured zero-shot
3. One-shot
4. Few-shot
5. Chain-of-thought
6. Tree-of-thought
7. Few-shot chain-of-thought
8. Few-shot tree-of-thought

## Evaluation Pipeline

```mermaid
flowchart TD
    A[Synthetic Clinical Cases] --> B[Dataset Validation]
    B --> C[Development and Test Split]
    C --> D[Eight Prompting Strategies]
    D --> E[GPT-5-mini]
    E --> F[Structured JSON Responses]
    F --> G[Evaluation Pipeline]
    G --> H[Classification Metrics]
    G --> I[Failure Analysis]
    G --> J[Confidence Analysis]
```

## Representation Learning

An additional experiment investigates contextual representations extracted from BioClinicalBERT.

Mean-pooled hidden-layer embeddings are used as fixed features for a balanced logistic regression classifier.

The experiment also examines embedding similarity and shared-template effects between the development and test partitions.

## Key Findings

- Representative examples improved classification performance more than additional reasoning instructions.
- Missing clinical information remained difficult to identify.
- High model confidence did not guarantee correctness.
- Shared synthetic templates introduced potential shortcuts in embedding-based classification.

## Technologies

| Category | Technologies |
|---|---|
| Programming | Python |
| LLM Integration | OpenAI Responses API, GPT-5-mini |
| Natural Language Processing | BioClinicalBERT, Hugging Face Transformers |
| Machine Learning | PyTorch, scikit-learn |
| Data Processing | pandas, NumPy |
| Experimentation | Jupyter Notebook, Google Colab |

## Limitations

- Synthetic cases do not establish clinical generalization.
- Shared case templates introduce structural similarity between development and test examples.
- Evaluation is limited to a single LLM and a small dataset.
- Model confidence was not reliably calibrated.
- Evidence quality and suggested corrections were not independently clinically validated.

## Data and Reproducibility

The study uses 120 synthetic gynecologic postoperative cases. No real patient records or protected health information were used.

The experimental workflow separates development and test cases, uses a consistent structured output schema, and evaluates all prompting strategies on the same held-out test set.

## Getting Started

Clone the repository:

```bash
git clone https://github.com/ashka-pandya/clinical-llm-safety-evaluation.git
cd clinical-llm-safety-evaluation
pip install -r requirements.txt
```

Open `clinical_llm_safety_evaluation.ipynb` using Google Colab.

### Execution Instructions

1. Upload the included synthetic dataset.
2. Run the dataset validation and preprocessing cells.
3. Provide an OpenAI API key through the secure input prompt.
4. Execute the desired prompting and evaluation experiments.

The notebook also includes an embedding-based classification experiment using BioClinicalBERT.

### Reproducibility Note

The original experiment evaluated eight prompting strategies across 96 held-out synthetic cases.

The original prediction checkpoint is not included in this repository. Reported metrics reflect the original experimental run, and repeated runs may produce different results.

Notebook outputs have been cleared for public distribution.

Running the full LLM evaluation may incur API costs.


## Disclaimer

This project is intended for academic research and educational purposes. It is not a validated clinical decision-support system.

---

Developed as part of the MS in Artificial Intelligence program at The University of Texas at Austin.
