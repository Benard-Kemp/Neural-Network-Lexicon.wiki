# Positional Encoding

## Short Definition
Positional encoding injects sequence order information into attention-based models.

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