# Self-Attention

## Short Definition
Self-attention relates elements within the same input sequence to each other.

## Definition
The attention mechanism computes how strongly different parts of an input should influence each other when producing an output. Instead of processing all inputs equally, attention assigns higher importance to elements that are more relevant for the current prediction.

This allows models to dynamically select information rather than compressing everything into a fixed representation.

## Why It Matters
It enables models to capture long-range dependencies efficiently.

## How It Works (Conceptually)
- Queries, keys, and values come from the same input
- Each element attends to all others
- Contextual representations are formed

## Minimal Python Example
```python
context = sum(w * v for w, v in zip(weights, values))
```


## Common Pitfalls

* Ignoring quadratic complexity
* Treating self-attention as order-aware by default
* Forgetting positional information

## Related Concepts

* Attention Mechanism
* Positional Encoding
* Transformers