# Attention Mechanism

## Short Definition
Attention allows a model to focus on the most relevant parts of its input when making predictions.

## Definition
The attention mechanism computes how strongly different parts of an input should influence each other when producing an output. Instead of processing all inputs equally, attention assigns higher importance to elements that are more relevant for the current prediction.

This allows models to dynamically select information rather than compressing everything into a fixed representation.

## Why It Matters
Attention improves performance on sequence tasks by avoiding information bottlenecks.

## How It Works (Conceptually)
- Compute relevance scores between elements
- Weight inputs based on relevance
- Aggregate weighted information

## Minimal Python Example
```python
scores = [q * k for q, k in zip(query, keys)]
weights = softmax(scores)
```


## Common Pitfalls

* Assuming attention is only for transformers
* Ignoring computational cost
* Confusing attention with memory

## Related Concepts

* Transformers
* [Self-Attention](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Self%E2%80%90Attention)
* [Sequence Models](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Sequence-Models)