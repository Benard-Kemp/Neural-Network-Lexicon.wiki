# Weight Initialization

## Short Definition
Weight initialization defines starting values for model parameters.

## Definition
Weight initialization defines the initial values of weights before training begins. Proper initialization helps maintain stable gradient flow and accelerates convergence.

Poor initialization can lead to vanishing or exploding gradients, especially in deep networks.

## Why It Matters
Poor initialization can prevent learning entirely.

## How It Works (Conceptually)
- Too small → vanishing gradients
- Too large → exploding gradients
- Balanced → stable training

## Minimal Python Example
```python
import random
weight = random.uniform(-0.1, 0.1)
```

## Common Pitfalls

* Initializing all weights equally
* Ignoring layer depth
* Copying defaults blindly

## Related Concepts

* Vanishing Gradients
* Exploding Gradients
* Training Stability
