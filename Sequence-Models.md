# Sequence Models

## Short Definition
Sequence models process ordered data such as text or time series.

## Why It Matters
Many real-world problems involve sequential dependencies.

## How It Works (Conceptually)
- Process inputs step-by-step or in parallel
- Maintain contextual information
- Predict outputs conditioned on order

## Minimal Python Example
```python
state = update(state, input_t)
```


## Common Pitfalls

* Ignoring long-range dependencies
* Treating sequences as independent samples
* Forgetting padding and masking

## Related Concepts

* RNNs
* Transformers
* Attention