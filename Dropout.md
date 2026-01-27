# Dropout

## Short Definition
Dropout is a regularization technique that randomly disables neurons during training.

## Why It Matters
Dropout reduces overfitting by preventing neurons from relying too heavily on each other.

## How It Works (Conceptually)
- During training, some neuron outputs are set to zero
- The network learns redundant, more robust representations
- During inference, all neurons are active

## Minimal Python Example
```python
import random

def dropout(x, rate=0.5):
    return x if random.random() > rate else 0.0
```

## Common Pitfalls

* Using dropout during inference
* Applying dropout to very small networks
* Using excessive dropout rates

## Related Concepts

* Regularization
* Overfitting
* Model Robustness