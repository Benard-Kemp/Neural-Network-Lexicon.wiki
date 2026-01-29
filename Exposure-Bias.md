# Exposure Bias

## Short Definition
Exposure bias arises when training and inference differ.

## Definition
Exposure bias occurs when a sequence model is trained using true previous outputs (teacher forcing) but must rely on its own predictions during inference. Errors can compound because the model has never seen its own mistakes during training.

This can degrade performance on long sequences.

## Why It Matters
Exposure bias limits real-world sequence performance.

## How It Works (Conceptually)
- Training uses correct history
- Inference uses predicted history
- Errors accumulate over time

## Minimal Python Example
```python
# prediction feeds back into model
```


## Common Pitfalls

* Ignoring mismatch effects
* Using teacher forcing exclusively
* Not testing long sequences

## Related Concepts

* Teacher Forcing
* Sequence Models
* Inference Stability