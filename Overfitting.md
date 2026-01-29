# Overfitting

## Short Definition
Overfitting occurs when a model memorizes training data instead of learning patterns.

## Definition
An overfitted model performs well on training data but poorly on unseen data. This happens when the model captures noise instead of general patterns.

Overfitting is a symptom of excessive model capacity, insufficient data, or overly long training.


## Why It Matters
An overfitted model performs well on training data but poorly on new data.

## How It Works (Conceptually)
- Model becomes too complex
- Noise is learned as signal
- Generalization fails

## Minimal Python Example


# Symptom: training loss ↓, validation loss ↑


## Common Pitfalls

* Adding unnecessary layers
* Training too many epochs
* Ignoring validation data


## Related Concepts

* Regularization
* Bias–Variance Tradeoff
* Early Stopping
