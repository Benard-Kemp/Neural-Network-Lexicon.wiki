# Masking

## Short Definition
Masking prevents models from attending to certain inputs.

## Definition
Masking prevents models from attending to invalid, padded, or future elements. It ensures correct learning behavior in variable-length sequences and autoregressive models.

Masks are applied to attention scores before normalization.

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

* [Self-Attention](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Self%E2%80%90Attention)
* [Sequence Models](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Sequence-Models)
* Transformers