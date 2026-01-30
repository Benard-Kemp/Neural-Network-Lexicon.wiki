# Activation Functions

## Short Definition
An activation function transforms a neuron’s raw output into a non-linear signal.

## Definition
Activation functions transform the raw output of a neuron into a form that allows neural networks to model complex patterns. Without activation functions, stacked layers would collapse into a single linear transformation.

By applying non-linear transformations, activation functions allow networks to approximate highly complex functions and decision boundaries.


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
👉 Run the full example: [examples/03_activation_functions/sigmoid.py](https://github.com/Benard-Kemp/Neural-Network-Lexicon/blob/main/examples/03_activation_functions/sigmoid.py)

## Common Pitfalls

* Using sigmoid everywhere
* Forgetting activation in hidden layers
* Ignoring vanishing gradients

## Related Concepts

* [Neuron](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Neuron)
* [Forward Pass](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Forward-Pass)
* Vanishing Gradients
