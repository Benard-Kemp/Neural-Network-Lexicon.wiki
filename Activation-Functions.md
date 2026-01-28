# Activation Functions

## Short Definition
An activation function transforms a neuron’s raw output into a non-linear signal.

## Why It Matters
Without activation functions, neural networks collapse into simple linear models and cannot learn complex patterns.

## How It Works (Conceptually)
The activation function is applied *after* the weighted sum and bias.

Common effects:
- Introduces non-linearity
- Controls output range
- Influences gradient flow

## Minimal Python Example
```python
import math

def sigmoid(x):
    return 1 / (1 + math.exp(-x))
```

## Common Pitfalls

* Using sigmoid everywhere
* Forgetting activation in hidden layers
* Ignoring vanishing gradients

## Related Concepts

* [Neuron](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Neuron)
* [Forward Pass](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Forward-Pass)
* Vanishing Gradients
