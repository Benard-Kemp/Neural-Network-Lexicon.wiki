# Backpropagation

## Short Definition
Backpropagation computes how each weight and bias contributes to the loss.

## Why It Matters
Without backpropagation, neural networks cannot learn.

## How It Works (Conceptually)
1. Compute loss
2. Apply the chain rule
3. Calculate gradients
4. Update parameters

## Minimal Python Example
```python
gradient = 2 * (prediction - target)
```

## Common Pitfalls

* Treating it as a black box
* Forgetting gradient signs
* Mixing math symbols and code

## Related Concepts

* [Chain Rule](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Chain-Rule)
* [Gradients](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Gradients)
* Optimization