# Neuron

## Short Definition
A neuron is the smallest computational unit in a neural network. It takes multiple inputs, combines them using weights and a bias, and produces a single output.

# Definition
A neuron is a simple mathematical function that combines multiple input values into a single output. Each input is multiplied by a weight, all weighted inputs are summed, and a bias term is added to shift the result. On its own, a neuron performs a linear computation.

Neurons become powerful only when they are combined into layers and paired with activation functions. In this way, complex models are built from many very simple, repeated units.


## Why It Matters
Every neural network is built from neurons. Understanding a neuron means understanding what a network actually computes at its most basic level.

## How It Works (Conceptually)
1. Multiply each input by its corresponding weight
2. Add all weighted inputs together
3. Add a bias term
4. (Optionally) apply an activation function

## Minimal Python Example
```python
def neuron(inputs, weights, bias):
    return sum(x * w for x, w in zip(inputs, weights)) + bias
```
👉 Run the full example:
[examples/01_neuron/basic_neuron.py](https://github.com/Benard-Kemp/Neural-Network-Lexicon/blob/main/examples/01_neuron/basic_neuron.py)

## Common Pitfalls

* Thinking neurons are intelligent by themselves
* Confusing weights with inputs
* Ignoring the role of bias

## Related Concepts

* Weights
* Bias
* Activation Function
* Forward Pass