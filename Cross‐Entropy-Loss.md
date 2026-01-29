# Cross-Entropy Loss

## Short Definition
Cross-entropy loss measures classification error probabilistically.

## Definition
Cross-entropy loss compares predicted probability distributions with true class labels. It strongly penalizes confident but incorrect predictions, making it well-suited for classification tasks.

It is the standard loss function for neural network classifiers.

## Why It Matters
Cross-entropy provides stable gradients for classification training.

## How It Works (Conceptually)
- Compare predicted probabilities to true labels
- Penalize incorrect confidence
- Produce a scalar loss

## Minimal Python Example
```python
loss = -log(predicted_prob)
```

## Common Pitfalls

* Applying to regression problems
* Forgetting softmax/logits relationship
* Misinterpreting loss scale

## Related Concepts

* Loss Functions
* Softmax
* Classification