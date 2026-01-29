# Model Interpretability

## Short Definition
Model interpretability is the ability to understand why a model makes a prediction.

## Definition
Model interpretability focuses on understanding how inputs influence outputs. Rather than treating models as black boxes, interpretability techniques aim to reveal feature importance, decision paths, or sensitivity.

This is critical in high-stakes or regulated applications.

## Why It Matters
Interpretable models build trust and enable debugging.

## How It Works (Conceptually)
- Analyze weights and activations
- Trace feature influence
- Compare input-output sensitivity

## Minimal Python Example
```python
importance = abs(weight)
```

## Common Pitfalls

* Treating explanations as exact truths
* Ignoring uncertainty
* Using interpretability only post-failure

## Related Concepts

* Feature Attribution
* Sparse Networks
* Debugging Models
