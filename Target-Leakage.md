# Target Leakage

## Short Definition
Target leakage occurs when features reveal the target value.

## Definition
Target leakage is a form of data leakage where input features contain information that directly or indirectly encodes the target variable, making prediction trivial during training but impossible in real use.

## Why It Matters
Target leakage creates models that appear extremely accurate but fail completely in production.

## How It Works (Conceptually)
- Feature construction uses future or target-related data
- Model learns shortcuts instead of patterns
- Evaluation metrics become meaningless

## Minimal Python Example
```python
# Feature accidentally includes the label
X["leaked_feature"] = y
```


## Common Pitfalls

* Using post-event features
* Aggregations over future data
* Poor feature validation

## Related Concepts

* Data Leakage
* Train/Test Contamination
* Evaluation Metrics
* Generalization