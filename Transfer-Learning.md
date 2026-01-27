# Transfer Learning

## Short Definition
Transfer learning reuses knowledge from a pre-trained model for a new task.

## Why It Matters
It drastically reduces training time and data requirements.

## How It Works (Conceptually)
- Start with a trained model
- Freeze some layers
- Fine-tune remaining layers

## Minimal Python Example
```python
for layer in frozen_layers:
    layer.trainable = False
```

## Common Pitfalls

* Freezing too many layers
* Using unrelated source tasks
* Overfitting small target datasets

## Related Concepts

* Fine-Tuning
* Pretrained Models
* Generalization
