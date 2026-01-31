# Class Imbalance

## Short Definition
Class imbalance occurs when classes are unevenly represented.

## Definition
Class imbalance arises when one or more classes dominate the dataset. Standard accuracy metrics can become misleading, and models may ignore minority classes.

## Why It Matters
In many real-world tasks, rare classes are the most important (fraud, disease, failures).

## How It Works (Conceptually)
- Loss dominated by majority class
- Model minimizes error by ignoring minorities
- Metrics hide poor minority performance

## Minimal Python Example
```python
class_counts = {0: 950, 1: 50}
```


## Common Pitfalls

* Using accuracy alone
* Ignoring recall and precision
* Failing to rebalance data

## Related Concepts

* Evaluation Metrics
* Loss Functions
* Calibration
* Fairness