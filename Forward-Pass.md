# Forward Pass

## Short Definition
The forward pass is the process of sending input data through the network to produce an output.

## Definition
The forward pass is the process by which input data flows through the network layer by layer to produce predictions. Each layer applies its weights, bias, and activation function before passing results to the next layer.

Every training step and every prediction begins with a forward pass.


## Why It Matters
Every prediction, evaluation, and training step begins with a forward pass.

## How It Works (Conceptually)
1. Inputs enter the first layer
2. Each layer computes weighted sums + bias
3. Activation functions are applied
4. Final output is produced

## Minimal Python Example
```python
def forward(inputs, weights, bias):
    z = sum(i*w for i, w in zip(inputs, weights)) + bias
    return z
```
👉 Run the full example:
[examples/04_forward_pass/forward_pass.py](https://github.com/Benard-Kemp/Neural-Network-Lexicon/blob/main/examples/04_forward_pass/forward_pass.py)

## Common Pitfalls

* Mixing forward and backward logic
* Forgetting to store intermediate values
* Applying activation inconsistently

## Related Concepts

* [Neuron](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Neuron)
* [Loss Function](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Loss-Function)
* [Backpropagation](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Backpropagation)