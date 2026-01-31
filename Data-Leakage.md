# Data Leakage

## Short Definition
Data leakage occurs when information from outside the training process improperly influences the model.

## Definition
Data leakage happens when a model is trained or evaluated using information that would not be available at prediction time. This can artificially inflate performance metrics and lead to models that fail catastrophically in real-world use.

Leakage often occurs unintentionally through preprocessing, feature engineering, or improper dataset splitting.

## Why It Matters
Data leakage produces misleadingly high accuracy and false confidence. Models affected by leakage appear to generalize well during evaluation but fail when deployed.

This is one of the most common and dangerous mistakes in machine learning.

## How It Works (Conceptually)
- Information from the validation or test set leaks into training
- The model indirectly “sees the answers”
- Evaluation metrics no longer reflect real-world performance

Leakage breaks the assumption of independent evaluation data.

## Minimal Python Example
```python
# Incorrect: normalization uses full dataset (leakage)
mean = full_dataset.mean()
```


## Common Pitfalls

* Normalizing before splitting data
* Feature engineering using future information
* Target leakage through proxy variables
* Reusing test data during model tuning

Related Concepts

* Train / Validation / Test Split
* Generalization
* Overfitting
* Evaluation Metrics