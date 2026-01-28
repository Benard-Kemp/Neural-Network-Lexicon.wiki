# Chain Rule

## Short Definition
The chain rule is a calculus rule for computing derivatives of composed functions.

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