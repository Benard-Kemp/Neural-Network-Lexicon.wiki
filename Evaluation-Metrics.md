# Evaluation Metrics

## Short Definition
Evaluation metrics measure model performance beyond training loss.

## Definition
Evaluation metrics quantify how well a model performs on unseen data. Unlike loss functions, metrics are often task-specific and designed for human interpretation.

Choosing the right metric is crucial for meaningful evaluation.

## Why It Matters
Loss alone does not tell the full story.

## How It Works (Conceptually)
- Choose task-appropriate metrics
- Evaluate on unseen data
- Compare models fairly

## Minimal Python Example
```python
metric = correct_predictions / total
```

## Common Pitfalls

* Using the wrong metric
* Evaluating on training data
* Ignoring class imbalance

## Related Concepts

* Accuracy vs Loss
* Model Evaluation
* Generalization