# Neuron

## Short Definition
A neuron is the smallest computational unit in a neural network. It takes multiple inputs, combines them using weights and a bias, and produces a single output.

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

## Common Pitfalls

* Thinking neurons are intelligent by themselves
* Confusing weights with inputs
* Ignoring the role of bias

## Related Concepts

* Weights
* Bias
* Activation Function
* Forward Pass