# Residual Connections

## Short Definition
Residual connections add layer inputs directly to their outputs.

## Why It Matters
They enable training of very deep networks.

## How It Works (Conceptually)
- Bypass transformation layers
- Preserve gradient flow
- Stabilize training

## Minimal Python Example
```python
output = layer(x) + x
```

## Common Pitfalls

* Shape mismatches
* Overusing residuals unnecessarily
* Forgetting normalization

## Related Concepts

* Deep Networks
* Gradient Flow
* Transformers