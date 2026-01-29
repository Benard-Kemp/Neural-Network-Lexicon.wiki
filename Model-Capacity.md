# Model Capacity

## Short Definition
Model capacity refers to how complex a function a model can represent.

## Definition
Model capacity reflects the flexibility of a neural network to fit data. It is influenced by the number of parameters, layers, and neurons. Higher capacity enables modeling complex relationships but increases overfitting risk.

Choosing appropriate capacity depends on dataset size and task complexity.

## Why It Matters
Too little capacity underfits; too much capacity overfits.

## How It Works (Conceptually)
Capacity increases with:
- More layers
- More neurons
- More parameters

## Minimal Python Example
```python
capacity = num_layers * neurons_per_layer
```

## Common Pitfalls

* Overbuilding models
* Ignoring dataset size
* Confusing capacity with performance

## Related Concepts

* Bias–Variance Tradeoff
* Overfitting
* Architecture Design
