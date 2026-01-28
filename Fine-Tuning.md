# Fine-Tuning

## Short Definition
Fine-tuning adjusts a pre-trained model to a specific task.

## Why It Matters
It adapts general features to task-specific patterns.

## How It Works (Conceptually)
- Start with pretrained weights
- Unfreeze selected layers
- Train with a low learning rate

## Minimal Python Example
```python
learning_rate = 0.0001
```

## Common Pitfalls

* Using high learning rates
* Unfreezing everything at once
* Overfitting small datasets

## Related Concepts

* Transfer Learning
* Learning Rate Schedules
* Generalization
