# Gradients

## Short Definition
A gradient measures how much a parameter affects the loss.

## Definition
A gradient indicates the direction and magnitude of change needed to reduce loss. Each weight and bias in a neural network has an associated gradient that describes how sensitive the loss is to that parameter.

Gradients are the signals that drive learning during training.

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

* [Backpropagation](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Backpropagation)
* [Gradient Descent](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Gradient-Descent)
* [Learning Rate](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Learning-Rate)
