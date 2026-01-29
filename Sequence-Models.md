# Sequence Models

## Short Definition
Sequence models process ordered data such as text or time series.

## Definition
Sequence models are designed to handle data where order matters, such as text, audio, and time series. They capture dependencies between elements across time or position.

Modern sequence models rely heavily on attention mechanisms.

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