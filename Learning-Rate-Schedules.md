# Learning Rate Schedules

## Short Definition
A learning rate schedule changes the learning rate during training.

## Definition
A learning rate schedule adjusts the step size used by gradient descent as training progresses. Early in training, larger learning rates help the model make rapid progress, while later smaller learning rates allow fine-grained adjustments.

This dynamic approach often leads to faster convergence and better final performance than using a fixed learning rate.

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