# Residual Connections

## Short Definition
Residual connections add layer inputs directly to their outputs.

## Definition
Residual connections allow information to bypass transformation layers by adding the original input to the layer’s output. This helps preserve gradient flow and enables training of very deep networks.

They effectively allow layers to learn corrections rather than full transformations.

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