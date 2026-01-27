# Regularization

## Short Definition
Regularization is a set of techniques used to prevent a neural network from overfitting.

## Why It Matters
Without regularization, models often memorize training data instead of learning general patterns.

## How It Works (Conceptually)
Regularization discourages overly complex models by:
- Penalizing large weights
- Reducing model capacity
- Adding controlled noise during training

## Minimal Python Example
```python
loss = data_loss + lambda_reg * (weight ** 2)
```

## Common Pitfalls

Applying regularization blindly
Using too strong penalties
Forgetting to tune regularization strength

## Related Concepts

Overfitting
Bias–Variance Tradeoff
Dropout