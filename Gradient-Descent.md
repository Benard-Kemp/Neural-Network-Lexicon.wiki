# Gradient Descent

## Short Definition
Gradient descent updates parameters in the direction that reduces loss.

## Definition
Gradient descent is an optimization method that adjusts weights and biases in the direction that reduces loss. It uses gradients to determine how parameters should change.

By repeatedly applying small updates, the model gradually improves its predictions.


## Why It Matters
It is the engine that drives learning in neural networks.

## How It Works (Conceptually)
- Compute gradients
- Move parameters in the opposite direction
- Repeat iteratively

## Minimal Python Example
```python
weight -= learning_rate * gradient
```
👉 Run the full example:
[examples/06_gradients_and_updates/mse_gradients.py](https://github.com/Benard-Kemp/Neural-Network-Lexicon/blob/main/examples/06_gradients_and_updates/mse_gradients.py)

## Common Pitfalls

* Learning rate too high or too low
* Expecting instant convergence
* Ignoring local minima

## Related Concepts

* [Learning Rate](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Learning-Rate)
* Optimization
* [Loss Function](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Loss-Function)
