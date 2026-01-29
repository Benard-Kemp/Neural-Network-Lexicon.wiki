# Chain Rule

## Short Definition
The chain rule is a calculus rule for computing derivatives of composed functions.

## Definition
The chain rule is a fundamental calculus principle that explains how changes propagate through nested functions. In neural networks, each layer applies a function to the output of the previous layer, creating a deep composition of functions.

Backpropagation relies entirely on the chain rule to efficiently compute gradients across many layers.

## Why It Matters
Backpropagation is impossible without the chain rule.

## How It Works (Conceptually)
When functions are nested, gradients propagate backward by multiplying local derivatives.

## Minimal Python Example
```python
dz_dx = dz_dy * dy_dx
```

## Common Pitfalls

* Treating the chain rule as magic
* Mixing symbolic math with code
* Forgetting gradient direction

## Related Concepts

* [Backpropagation](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Backpropagation)
* [Gradients](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Gradients)
* Derivatives