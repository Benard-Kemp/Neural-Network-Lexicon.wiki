# Bias–Variance Tradeoff

## Short Definition
The bias–variance tradeoff describes the balance between underfitting and overfitting.

## Definition
The bias–variance tradeoff describes how model errors arise from two competing sources. High-bias models are too simple and fail to capture patterns, while high-variance models are too complex and fit noise.

Effective model design seeks a balance that minimizes total generalization error.

## Why It Matters
Understanding this tradeoff guides model complexity and training decisions.

## How It Works (Conceptually)
- High bias → model too simple
- High variance → model too complex
- Goal: minimize total error

## Minimal Python Example
```python
total_error = bias_error + variance_error
```

## Common Pitfalls

* Assuming more complexity always helps
* Ignoring data size
* Misdiagnosing training issues

## Related Concepts

* [Overfitting](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Overfitting)
* [Regularization](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Regularization)
* [Model Capacity](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Model-Capacity)
