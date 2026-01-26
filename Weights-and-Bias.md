# Weights and Bias

## Short Definition
Weights determine how important each input is, while the bias shifts the output independently of the inputs.

## Why It Matters
Learning in neural networks is primarily the process of adjusting weights and biases to reduce error.

## How It Works (Conceptually)
- **Weights** scale inputs up or down
- **Bias** allows the neuron to shift its output even when inputs are zero

## Minimal Python Example
```python
inputs = [1.0, 2.0]
weights = [0.5, -1.0]
bias = 0.1

output = sum(i*w for i, w in zip(inputs, weights)) + bias
```

## Common Pitfalls

* Treating bias as just another input
* Initializing all weights to zero
* Forgetting that bias is trainable

## Related Concepts

* Neuron
* Gradient Descent
* Backpropagation

