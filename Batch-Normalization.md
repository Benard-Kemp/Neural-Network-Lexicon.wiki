# Batch Normalization

## Short Definition
Batch normalization normalizes activations within a layer during training.

## Definition
Batch normalization standardizes layer activations based on the mean and variance of each mini-batch. This reduces internal distribution shifts during training and stabilizes gradient flow.

In addition to normalization, batch normalization introduces learnable scale and shift parameters, allowing the network to retain expressive power.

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

* [Normalization](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Normalization)
* Training Stability
* Deep Networks
