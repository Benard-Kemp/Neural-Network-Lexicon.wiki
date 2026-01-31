# Pruning

## Short Definition
Pruning removes unimportant weights or neurons from a neural network.

## Definition
Pruning reduces model size by eliminating weights or neurons that contribute little to performance. This simplifies the model while preserving most of its predictive power.

Pruning can be applied during training or as a post-training optimization step.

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

* [Sparse Neural Networks](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Sparse-Neural-Networks)
* Model Compression
* Efficiency