# Quantization

## Short Definition
Quantization reduces numerical precision of weights and activations.

## Why It Matters
It enables faster inference and lower memory usage.

## How It Works (Conceptually)
- Convert floating-point values to lower precision
- Trade accuracy for efficiency
- Often applied after training

## Minimal Python Example
```python
quantized = int(weight * scale)
```

## Common Pitfalls

* Quantizing too early
* Ignoring accuracy loss
* Using incompatible hardware

## Related Concepts

* Model Compression
* Deployment
* Efficiency
