# Output Layers

## Short Definition
The output layer produces the final predictions of a neural network.

## Definition
The output layer is the final layer in a neural network and defines the form, meaning, and interpretation of the model’s predictions. Its structure and activation function depend on the task being solved, such as regression, binary classification, or multi-class classification.

Unlike hidden layers, the output layer is tightly coupled to the loss function and evaluation metrics.

## Why It Matters
The output layer determines:
- what the model predicts
- how predictions are interpreted
- which loss function is valid
- how confidence is expressed

An incorrect output layer can make an otherwise correct model unusable.

## How It Works (Conceptually)
- Hidden layers compute internal representations
- The output layer maps representations to task-specific outputs
- An activation function (or none) shapes the output range
- The loss function compares outputs to targets

The output layer defines the *semantic meaning* of predictions.

## Minimal Python Example
```python
# Regression output (no activation)
y_pred = z

# Binary classification output
y_pred = 1 / (1 + exp(-z))  # sigmoid

# Multi-class classification output
y_pred = softmax(logits)
```


## Common Pitfalls

* Using the wrong activation for the task
* Mixing logits and probabilities
* Applying softmax twice
* Pairing incompatible loss functions
* Interpreting outputs without calibration

## Related Concepts

* Loss Functions
* Activation Functions
* Model Confidence
* Evaluation Metrics