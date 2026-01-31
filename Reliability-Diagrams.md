# Reliability Diagrams

## Short Definition
Reliability diagrams visualize how well model confidence matches accuracy.

## Definition
A reliability diagram is a calibration plot that compares predicted confidence to actual accuracy. Predictions are grouped into confidence bins (for example, 0.0–0.1, 0.1–0.2, etc.), and for each bin, the average predicted confidence is plotted against the observed accuracy.

If a model is perfectly calibrated, the points lie on the diagonal line where confidence equals accuracy.

## Why It Matters
Accuracy alone does not reveal whether a model’s confidence can be trusted. Reliability diagrams show whether a model is:
- overconfident (confidence > accuracy)
- underconfident (confidence < accuracy)
- well-calibrated

This is critical in decision-making systems where confidence thresholds are used.

## How It Works (Conceptually)
- Collect model predictions and confidences
- Group predictions into confidence bins
- Compute accuracy within each bin
- Plot accuracy vs confidence

Deviation from the diagonal indicates miscalibration.

## Minimal Python Example
```python
confidence_bins = [0.2, 0.4, 0.6, 0.8]
accuracy_per_bin = [0.1, 0.35, 0.55, 0.75]
```


## Common Pitfalls

* Using too few or too many bins
* Interpreting small-sample bins
* Assuming calibration holds across datasets
* Ignoring class imbalance

## Related Concepts

* Calibration
* Model Confidence
* Uncertainty Estimation
* Evaluation Metrics