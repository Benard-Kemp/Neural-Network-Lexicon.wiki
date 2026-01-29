# Layer Normalization

## Short Definition
Layer normalization normalizes activations within a layer per sample.

## Definition
Layer normalization standardizes activations across features within a single sample. Unlike batch normalization, it does not depend on batch statistics, making it effective for small or variable batch sizes.

It is commonly used in sequence models and transformers.

## Why It Matters
It stabilizes training when batch sizes are small or variable.

## How It Works (Conceptually)
- Normalize across features
- Learn scale and shift
- Independent of batch size

## Minimal Python Example
```python
normalized = (x - mean) / std
```


## Common Pitfalls

* Confusing with batch normalization
* Ignoring inference behavior
* Over-normalizing representations

## Related Concepts

* Batch Normalization
* Training Stability
* Transformers