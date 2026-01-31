# Accuracy vs Loss

## Short Definition
Accuracy measures correctness; loss measures error magnitude.

## Definition
Accuracy indicates how often predictions are correct, while loss quantifies how wrong predictions are. Loss functions provide smooth signals for optimization, whereas accuracy is often non-differentiable and unsuitable for training.

Both metrics are necessary but serve different purposes.

## Why It Matters
Optimizing accuracy directly often fails during training.

## How It Works (Conceptually)
- Loss guides learning
- Accuracy evaluates results
- They serve different purposes

## Minimal Python Example
```python
accuracy = correct / total
```

## Common Pitfalls

* Using accuracy as loss
* Ignoring loss trends
* Misinterpreting metrics

## Related Concepts

* [Loss Function](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Loss-Function)
* [Evaluation Metrics](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Evaluation-Metrics)
* [Training Monitoring](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Training-Monitoring)

