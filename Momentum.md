# Momentum

## Short Definition
Momentum accelerates gradient descent by accumulating past gradients.

## Why It Matters
Momentum helps optimization escape shallow minima and noisy gradients.

## How It Works (Conceptually)
Updates gain “velocity” over time, smoothing learning.

## Minimal Python Example
```python
velocity = beta * velocity + gradient
weight -= learning_rate * velocity
```

## Common Pitfalls

* Using momentum without tuning
* Confusing it with learning rate
* Overshooting minima

## Related Concepts

* Gradient Descent
* Optimization
* Adam Optimizer