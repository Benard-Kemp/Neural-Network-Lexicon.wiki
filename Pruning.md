# Pruning

## Short Definition
Pruning removes unimportant weights or neurons from a neural network.

## Why It Matters
It reduces model size and improves efficiency.

## How It Works (Conceptually)
- Identify low-importance parameters
- Remove or zero them out
- Optionally retrain the network

## Minimal Python Example
```python
if abs(weight) < threshold:
    weight = 0.0
```


## Common Pitfalls

* Pruning too aggressively
* Skipping retraining
* Assuming pruned models always perform better

## Related Concepts

* Sparse Neural Networks
* Model Compression
* Efficiency