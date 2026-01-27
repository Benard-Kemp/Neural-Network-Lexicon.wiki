## Short Definition
A gradient measures how much a parameter affects the loss.

## Why It Matters
Gradients tell the network how to improve.

## How It Works (Conceptually)
- Positive gradient → parameter increases loss
- Negative gradient → parameter decreases loss
- Zero gradient → no learning

## Minimal Python Example
```python
gradient = prediction - target
```

## Common Pitfalls

* Ignoring gradient scale
* Confusing gradients with loss
* Forgetting to reset gradients

## Related Concepts

* Backpropagation
* Gradient Descent
* Learning Rate
