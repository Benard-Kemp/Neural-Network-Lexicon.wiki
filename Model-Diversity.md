# Model Diversity

## Short Definition
Model diversity measures differences among ensemble members.

## Definition
Model diversity refers to how differently individual models in an ensemble behave. High diversity ensures that models make uncorrelated errors, which is crucial for ensemble effectiveness.

Diversity can be achieved through data, architecture, or training variations.

## Why It Matters
Without diversity, ensembles provide little benefit.

## How It Works (Conceptually)
- Vary data subsets
- Use different architectures
- Alter training conditions

## Minimal Python Example
```python
models = train_with_random_seeds()
```

## Common Pitfalls

* Training identical models
* Assuming size implies diversity
* Ignoring error correlation

##Related Concepts

* Ensemble Methods
* Bias–Variance Tradeoff
* Robustness