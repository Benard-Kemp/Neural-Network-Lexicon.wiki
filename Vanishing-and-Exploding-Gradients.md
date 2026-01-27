# Vanishing and Exploding Gradients

## Short Definition
Gradients that become too small or too large during backpropagation.

## Why It Matters
They prevent deep networks from learning effectively.

## How It Works (Conceptually)
- Repeated multiplication shrinks or amplifies gradients
- Deep networks amplify the effect

## Minimal Python Example
```python
gradient *= weight
```

## Common Pitfalls

* Using deep networks without safeguards
* Ignoring activation choices
* Forgetting normalization

## Related Concepts

* Activation Functions
* Weight Initialization
* Normalization
