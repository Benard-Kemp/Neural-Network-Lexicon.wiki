# Batch vs Mini-Batch Training

## Short Definition
Batching defines how many training samples are processed before updating model parameters.

## Why It Matters
Batch size affects training speed, stability, and generalization.

## How It Works (Conceptually)
- **Batch Gradient Descent**: uses all data
- **Mini-Batch Gradient Descent**: uses small subsets
- **Stochastic Gradient Descent**: uses one sample

## Minimal Python Example
```python
for batch in data_batches:
    train_step(batch)
```

## Common Pitfalls

* Confusing iterations with epochs
* Using batch sizes too large for memory
* Assuming bigger batches are always better


## Related Concepts

* Epochs
* Gradient Descent
* Training Loop