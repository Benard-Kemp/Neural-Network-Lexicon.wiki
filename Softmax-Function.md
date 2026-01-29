# Softmax Function

## Short Definition
Softmax converts raw scores into probabilities.

## Definition
The softmax function transforms a vector of real-valued scores into a probability distribution. Each output lies between 0 and 1, and all outputs sum to 1.

Softmax is typically used in the final layer of multi-class classifiers.

## Why It Matters
Softmax enables probabilistic interpretation of model outputs.

## How It Works (Conceptually)
- Exponentiate scores
- Normalize by total sum
- Emphasize relative differences

## Minimal Python Example
```python
probs = [exp(x)/sum(exp(scores)) for x in scores]
```


## Common Pitfalls

* Numerical instability
* Using softmax for binary classification unnecessarily
* Confusing logits with probabilities

## Related Concepts

* Cross-Entropy Loss
* Classification
* Output Layers