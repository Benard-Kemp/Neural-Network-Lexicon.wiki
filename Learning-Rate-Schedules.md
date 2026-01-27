# Learning Rate Schedules

## Short Definition
A learning rate schedule changes the learning rate during training.

## Why It Matters
A fixed learning rate is rarely optimal for the entire training process.

## How It Works (Conceptually)
- Start with a larger learning rate for fast progress
- Reduce it over time to refine the solution
- Helps stabilize convergence

## Minimal Python Example
```python
learning_rate *= decay
```


## Common Pitfalls

* Decaying too quickly
* Never decaying at all
* Copying schedules without understanding

## Related Concepts

* Learning Rate
* Gradient Descent
* Training Stability