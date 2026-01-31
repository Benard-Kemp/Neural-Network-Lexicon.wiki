# Concept Drift

## Short Definition
Concept drift occurs when the relationship between inputs and targets changes over time.

## Definition
Concept drift refers to changes in the underlying data-generating process such that the patterns learned during training are no longer valid. Unlike distribution shift, concept drift specifically affects the relationship between features and labels, not just the input distribution.

Concept drift is common in real-world, time-dependent systems.

## Why It Matters
A model may continue receiving familiar-looking data while silently becoming incorrect. Concept drift can degrade performance even when no obvious data shift is visible.

## How It Works (Conceptually)
- The environment evolves over time
- The mapping from inputs to outputs changes
- Previously learned patterns become outdated
- Model predictions become unreliable

## Minimal Python Example
```python
# Yesterday: y = 2x
# Today:     y = -x
```


## Common Pitfalls

* Assuming static relationships
* Confusing drift with noise
* Evaluating only on historical test sets
* Ignoring temporal validation

## Related Concepts

* Distribution Shift
* Model Monitoring
* Generalization
* Data Drift