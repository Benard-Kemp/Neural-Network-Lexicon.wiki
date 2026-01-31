# Model Confidence

## Short Definition
Model confidence expresses how strongly a model believes in its prediction.

## Definition
Model confidence is a numerical or categorical indication of how certain a neural network is about a specific prediction. In classification tasks, confidence is often represented by predicted probabilities, such as the highest softmax output.

Importantly, confidence reflects the model’s internal belief, not whether the prediction is actually correct. A model can be highly confident and still wrong.

## Why It Matters
Confidence is often used to drive decisions such as:
- accepting or rejecting predictions
- triggering human review
- ranking or filtering results

If confidence is misunderstood or misused, systems can fail silently and dangerously.

## How It Works (Conceptually)
- The model produces raw outputs (logits)
- An activation (e.g. softmax or sigmoid) converts them to probabilities
- The highest probability is often interpreted as confidence

Confidence does **not** automatically account for uncertainty or unfamiliar inputs.

## Minimal Python Example
```python
predicted_probs = [0.05, 0.90, 0.05]
confidence = max(predicted_probs)
```


## Common Pitfalls

* Treating confidence as correctness
* Assuming probabilities are well-calibrated
* Ignoring out-of-distribution inputs
* Using confidence thresholds without validation

## Related Concepts

* [Uncertainty Estimation](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Uncertainty-Estimation)
* [Calibration](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Calibration)
* [Out-of-Distribution Detection](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Out%E2%80%90of%E2%80%90Distribution-Detection)
* [Prediction Aggregation](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Prediction-Aggregation)