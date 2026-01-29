# Feature Scaling

## Short Definition
Feature scaling rescales input features to comparable ranges.

## Definition
Feature scaling ensures that input features contribute proportionally during training. Without scaling, features with large numeric ranges can dominate gradient updates and destabilize optimization.

Common scaling methods include normalization and standardization.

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