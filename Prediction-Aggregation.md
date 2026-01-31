# Prediction Aggregation

## Short Definition
Prediction aggregation combines outputs from multiple models.

## Definition
Prediction aggregation defines how ensemble outputs are merged into a final prediction. Strategies vary depending on task type, such as averaging probabilities for classification or medians for regression.

Aggregation impacts both accuracy and uncertainty.

## Why It Matters
Poor aggregation negates ensemble benefits.

## How It Works (Conceptually)
- Collect predictions
- Apply aggregation rule
- Produce final output

## Minimal Python Example
```python
final = sum(preds) / len(preds)
```


## Common Pitfalls

* Aggregating incompatible outputs
* Ignoring confidence weights
* Mixing logits and probabilities

## Related Concepts

* [Ensemble Methods](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Ensemble-Methods)
* [Uncertainty Estimation](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Uncertainty-Estimation)
* [Output Layers](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Output-Layers)