# Expected Calibration Error (ECE)

## Short Definition
ECE measures how far model confidence deviates from actual accuracy.

## Definition
Expected Calibration Error quantifies miscalibration by grouping predictions into confidence bins and computing the weighted average difference between confidence and accuracy across bins.

ECE provides a single numeric summary of calibration quality.

## Why It Matters
A model can be accurate but poorly calibrated. ECE reveals whether predicted probabilities can be trusted.

## How It Works (Conceptually)
- Divide predictions into confidence bins
- Compute accuracy and confidence per bin
- Measure the absolute difference
- Average differences weighted by bin size

## Minimal Python Example
```python
ece = sum(bin_weight * abs(acc - conf))
```


## Common Pitfalls

* Over-reliance on a single metric
* Poor bin selection
* Ignoring sample size effects

## Related Concepts

* Calibration
* Reliability Diagrams
* Model Confidence
* Evaluation Metrics