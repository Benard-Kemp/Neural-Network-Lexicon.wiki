# Gradient Descent

## Short Definition
Gradient descent updates parameters in the direction that reduces loss.

## Why It Matters
It is the engine that drives learning in neural networks.

## How It Works (Conceptually)
- Compute gradients
- Move parameters in the opposite direction
- Repeat iteratively

## Minimal Python Example
```python
weight -= learning_rate * gradient
```

## Common Pitfalls

* Learning rate too high or too low
* Expecting instant convergence
* Ignoring local minima

## Related Concepts

* Learning Rate
* Optimization
* Loss Function
