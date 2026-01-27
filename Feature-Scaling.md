# Feature Scaling

## Short Definition
Feature scaling rescales input features to comparable ranges.

## Why It Matters
Unscaled features slow down or destabilize training.

## How It Works (Conceptually)
- Normalize or standardize inputs
- Prevent dominant features
- Improve gradient behavior

## Minimal Python Example
```python
scaled = (x - min_val) / (max_val - min_val)
```


## Common Pitfalls

* Scaling test data incorrectly
* Mixing scaling methods
* Ignoring feature distributions

## Related Concepts

* Normalization
* Training Stability
* Input Preprocessing