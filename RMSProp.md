# RMSProp

## Short Definition
RMSProp adapts learning rates based on recent gradient magnitudes.

## Definition
RMSProp scales parameter updates by the running average of squared gradients. This prevents large gradients from destabilizing training and allows smaller gradients to have meaningful impact.

It is particularly effective for non-stationary or noisy objectives.

## Why It Matters
It stabilizes training when gradients vary widely.

## How It Works (Conceptually)
- Keeps moving average of squared gradients
- Divides updates by gradient magnitude

## Minimal Python Example
```python
cache = decay * cache + (1 - decay) * grad**2
weight -= lr * grad / (cache**0.5 + eps)
```


## Common Pitfalls

* Forgetting numerical stability term
* Misinterpreting adaptive rates
* Using without understanding scale

## Related Concepts

* Adam
* Gradient Descent
* Learning Rate

