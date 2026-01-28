# Masking

## Short Definition
Masking prevents models from attending to certain inputs.

## Why It Matters
It handles padding, causality, and missing data.

## How It Works (Conceptually)
- Apply masks to attention scores
- Block invalid or future positions
- Preserve correct learning behavior

## Minimal Python Example
```python
if mask[i] == 0:
    score = -inf
```

## Common Pitfalls

* Forgetting to mask padding tokens
* Applying masks inconsistently
* Using incorrect mask shapes

## Related Concepts

* Self-Attention
* Sequence Models
* Transformers