# Adam Optimizer

## Short Definition
Adam combines momentum and adaptive learning rates.

## Definition
Adam (Adaptive Moment Estimation) tracks both the average gradient and the average squared gradient for each parameter. This allows it to adjust learning rates individually while maintaining momentum-like behavior.

Adam is widely used because it performs well with minimal tuning across many tasks.

## Why It Matters
Adam is widely used because it converges quickly with minimal tuning.

## How It Works (Conceptually)
- Tracks moving averages of gradients
- Scales updates per parameter
- Adapts step size automatically

## Minimal Python Example
```python
m = beta1 * m + (1 - beta1) * grad
v = beta2 * v + (1 - beta2) * (grad ** 2)
```

## Common Pitfalls

* Treating Adam as universally optimal
* Ignoring learning rate
* Overfitting due to fast convergence

## Related Concepts

* [Momentum](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Momentum)
* [RMSProp](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/RMSProp)
* Optimization
