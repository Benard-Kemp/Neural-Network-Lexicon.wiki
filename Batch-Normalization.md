# Batch Normalization

## Short Definition
Batch normalization normalizes activations within a layer during training.

## Why It Matters
It stabilizes training and allows higher learning rates.

## How It Works (Conceptually)
- Normalize activations per batch
- Learn scale and shift parameters
- Reduce internal covariate shift

## Minimal Python Example
```python
normalized = (x - batch_mean) / batch_std
```


## Common Pitfalls

* Applying batch norm during inference incorrectly
* Using very small batch sizes
* Treating it as pure normalization only

## Related Concepts

* Normalization
* Training Stability
* Deep Networks
