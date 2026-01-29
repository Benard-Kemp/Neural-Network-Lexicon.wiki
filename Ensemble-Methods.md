# Ensemble Methods

## Short Definition
Ensembles combine multiple models to improve performance.

## Definition
Ensemble methods aggregate predictions from multiple models to reduce variance and improve robustness. By combining diverse models, ensembles often outperform any single model.

Common approaches include averaging, voting, and stacking.

## Why It Matters
Ensembles improve accuracy and reliability.

## How It Works (Conceptually)
- Train multiple models
- Aggregate predictions
- Reduce individual model errors

## Minimal Python Example
```python
prediction = mean(model_preds)
```

## Common Pitfalls

* Lack of model diversity
* Increased inference cost
* Overcomplicating ensembles

## Related Concepts

* Model Robustness
* Uncertainty Estimation
* Generalization