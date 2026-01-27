# Dense (Fully Connected) Layers

## Short Definition
A dense layer connects every input neuron to every output neuron.

## Why It Matters
Dense layers are the foundation of most neural networks.

## How It Works (Conceptually)
- Each output is a weighted sum of all inputs
- Bias is added
- Activation function applied

## Minimal Python Example
```python
outputs = [sum(i*w for i, w in zip(inputs, weights))]
```

## Common Pitfalls

Overusing dense layers
Ignoring parameter explosion
Forgetting activation functions

## Related Concepts

Neuron
Hidden Layer
Model Capacity
