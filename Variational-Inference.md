# Variational Inference

## Short Definition
Variational inference approximates complex probability distributions.

## Definition
Variational inference replaces intractable probability distributions with simpler, parameterized approximations. It turns probabilistic inference into an optimization problem by minimizing divergence between distributions.

This makes Bayesian methods computationally feasible.

## Why It Matters
Exact Bayesian inference is usually impossible at scale.

## How It Works (Conceptually)
- Choose an approximate distribution
- Measure divergence from true posterior
- Optimize approximation parameters

## Minimal Python Example
```python
loss = KL(q || p)
```

## Common Pitfalls

* Poor approximation choices
* Ignoring approximation bias
* Confusing inference with training

## Related Concepts

* Bayesian Neural Networks
* KL Divergence
* Probabilistic Modeling