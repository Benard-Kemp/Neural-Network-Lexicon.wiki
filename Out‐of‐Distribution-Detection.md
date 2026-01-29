# Out-of-Distribution Detection

## Short Definition
OOD detection identifies unfamiliar inputs.

## Definition
Out-of-distribution (OOD) detection aims to recognize inputs that differ significantly from training data. Models often make confident but incorrect predictions on unfamiliar data.

Detecting OOD inputs improves safety and reliability.

## Why It Matters
Models should know when they do not know.

## How It Works (Conceptually)
- Monitor confidence signals
- Compare feature distributions
- Reject unfamiliar samples

## Minimal Python Example
```python
if confidence < threshold:
    reject()
```


## Common Pitfalls

* Treating OOD as misclassification
* Using training data for thresholds
* Ignoring distribution shift

## Related Concepts

* Uncertainty Estimation
* Robustness
* Deployment Monitoring