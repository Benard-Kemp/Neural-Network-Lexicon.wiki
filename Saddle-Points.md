# Saddle Points

## Short Definition
Saddle points are flat regions with mixed curvature.

## Definition
A saddle point is a location in parameter space where the gradient is zero, but the point is neither a minimum nor a maximum. In high-dimensional neural networks, saddle points are more common than local minima.

They can slow down training significantly.

## Why It Matters
Many training stalls are caused by saddle points, not bad minima.

## How It Works (Conceptually)
- Zero gradient
- Some directions go up, others go down
- Momentum helps escape

## Minimal Python Example
```python
gradient = 0
```


## Common Pitfalls

* Misidentifying saddle points as convergence
* Using plain gradient descent only
* Ignoring curvature information

## Related Concepts

* Loss Landscape
* Optimization
* Momentum