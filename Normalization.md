# Normalization

## Short Definition
Normalization rescales inputs or activations to improve training stability.

## Why It Matters
Well-scaled data trains faster and more reliably.

## How It Works (Conceptually)
- Centers values around zero
- Reduces variance across layers
- Improves gradient flow

## Minimal Python Example
```python
normalized = (x - mean) / std
```

## Common Pitfalls

* Normalizing inconsistently
* Mixing train and test statistics
* Over-normalizing small datasets

## Related Concepts

* Training Stability
* Vanishing Gradients
* Optimization
