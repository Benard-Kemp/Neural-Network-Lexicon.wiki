# Dense (Fully Connected) Layers

## Short Definition
A dense layer connects every input neuron to every output neuron.

## Definition
In a dense layer, each output neuron receives input from all neurons in the previous layer. This structure allows the layer to combine features freely, making dense layers highly expressive.

Dense layers are typically used near the output of networks where abstract features must be combined for final predictions.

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
