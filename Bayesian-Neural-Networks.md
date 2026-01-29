# Bayesian Neural Networks

## Short Definition
Bayesian neural networks model uncertainty in parameters.

## Definition
Bayesian neural networks (BNNs) treat weights and biases as probability distributions rather than fixed values. Instead of learning a single best parameter set, BNNs learn distributions that capture uncertainty arising from limited data or model ambiguity.

This probabilistic approach enables principled uncertainty estimation.

## Why It Matters
BNNs quantify uncertainty where confident mistakes are costly.

## How It Works (Conceptually)
- Replace point estimates with distributions
- Infer posterior over parameters
- Sample predictions from distributions

## Minimal Python Example
```python
weight ~ Normal(mean, variance)
```


## Common Pitfalls

* High computational cost
* Complex inference
* Misinterpreting uncertainty types

## Related Concepts

* Uncertainty Estimation
* Probabilistic Modeling
* Variational Inference