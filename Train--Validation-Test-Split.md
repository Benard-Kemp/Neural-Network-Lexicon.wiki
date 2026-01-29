# Train / Validation / Test Split

## Short Definition
Data is split into training, validation, and test sets to evaluate generalization.

## Definition
Splitting data into training, validation, and test sets ensures that model performance is evaluated on unseen data. The training set is used for learning, the validation set for tuning decisions, and the test set for final evaluation.

This separation prevents overly optimistic performance estimates.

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

