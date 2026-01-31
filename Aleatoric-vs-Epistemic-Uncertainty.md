# Aleatoric vs Epistemic Uncertainty

## Short Definition
Aleatoric uncertainty comes from data noise; epistemic uncertainty comes from model ignorance.

## Definition
Aleatoric uncertainty reflects inherent randomness in the data and cannot be reduced with more data. Epistemic uncertainty arises from limited knowledge and can be reduced by collecting more data or improving the model.

Distinguishing the two is critical for decision-making.

## Why It Matters
Knowing *why* a model is uncertain determines whether to gather more data, change the model, or accept inherent ambiguity.

## How It Works (Conceptually)
- Aleatoric: noise in observations
- Epistemic: uncertainty in parameters or structure
- Total uncertainty is their combination

## Minimal Python Example
```python
total_uncertainty = aleatoric + epistemic
```


## Common Pitfalls

Treating all uncertainty as the same
Ignoring epistemic uncertainty in deployment
Overconfidence with limited data

## Related Concepts

Uncertainty Estimation
Bayesian Neural Networks
Model Confidence
Robustness