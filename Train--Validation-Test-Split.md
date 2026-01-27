# Train / Validation / Test Split

## Short Definition
Data is split into training, validation, and test sets to evaluate generalization.

## Why It Matters
It prevents misleading performance estimates.

## How It Works (Conceptually)
- Train set: learning
- Validation set: tuning
- Test set: final evaluation

## Minimal Python Example
```python
train, val, test = split(data)
```

## Common Pitfalls

* Training on validation data
* Reusing test set repeatedly
* Data leakage

## Related Concepts

* Generalization
* Early Stopping
* Model Evaluation

