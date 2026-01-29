# Quantization

## Short Definition
Quantization reduces numerical precision of weights and activations.

## Definition
Quantization converts high-precision values (such as 32-bit floats) into lower-precision representations. This reduces memory usage and improves inference speed, especially on constrained hardware.

Quantization is commonly applied after training, but can also be integrated during training.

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
