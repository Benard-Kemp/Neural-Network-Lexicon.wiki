# Positional Encoding

## Short Definition
Positional encoding injects sequence order information into attention-based models.

## Definition
Because attention mechanisms are inherently order-agnostic, positional encoding provides sequence position information. This allows models to distinguish between different orderings of the same elements.

Encodings can be fixed or learned and are combined with input embeddings.

## Why It Matters
Attention alone is order-agnostic.

## How It Works (Conceptually)
- Encode position as vectors
- Add or combine with input embeddings
- Preserve sequence order

## Minimal Python Example
```python
position_embedding = embedding + position_vector
```


## Common Pitfalls

* Assuming attention understands order
* Mixing incompatible encodings
* Ignoring sequence length limits

## Related Concepts

* Self-Attention
* Transformers
* Sequence Models