# Decision Thresholding

## Short Definition
Decision thresholding converts probabilities into actions.

## Definition
Decision thresholding defines the probability cutoff at which a prediction is accepted as positive. The default threshold of 0.5 is often suboptimal.

## Why It Matters
Thresholds control trade-offs between false positives and false negatives.

## How It Works (Conceptually)
- Model outputs probabilities
- Threshold determines final decision
- Changing threshold shifts error balance

## Minimal Python Example
```python
prediction = prob >= threshold
```


## Common Pitfalls

* Using default thresholds blindly
* Ignoring cost asymmetry
* Failing to recalibrate thresholds

## Related Concepts

* Model Confidence
* Calibration
* Evaluation Metrics
* Cost-Sensitive Learning