# Calibration

## Short Definition
Calibration aligns confidence with accuracy.

## Definition
A calibrated model produces probabilities that reflect true likelihoods. For example, among predictions with 80% confidence, roughly 80% should be correct.

Poor calibration leads to overconfident or underconfident systems.

## Why It Matters
Reliable probabilities are essential for decision-making.

## How It Works (Conceptually)
- Compare confidence to accuracy
- Adjust probability outputs
- Validate on held-out data

## Minimal Python Example
```python
calibrated_prob = temperature_scale(logits)
```

## Common Pitfalls

* Ignoring probability quality
* Calibrating on training data
* Assuming accuracy implies calibration

## Related Concepts

* Uncertainty Estimation
* Evaluation Metrics
* Reliability Diagrams