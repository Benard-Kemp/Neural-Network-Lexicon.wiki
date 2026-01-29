# Explainability vs Interpretability

## Short Definition
Explainability and interpretability describe model understanding.

## Definition
Interpretability focuses on how understandable a model is by design, while explainability provides post-hoc explanations for model decisions. Simple models are often interpretable, while complex models require explanations.

Both aim to increase trust and transparency.

## Why It Matters
Understanding models improves trust, debugging, and adoption.

## How It Works (Conceptually)
- Interpretability: inherent transparency
- Explainability: external analysis
- Complementary approaches

## Minimal Python Example
```python
explanation = explain(model, input)
```

## Common Pitfalls

* Treating explanations as ground truth
* Ignoring model uncertainty
* Overreliance on visual explanations

## Related Concepts

* Model Interpretability
* Saliency Maps
* Responsible AI