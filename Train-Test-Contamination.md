# Train/Test Contamination

## Short Definition
Train/test contamination occurs when evaluation data influences training.

## Definition
Train/test contamination happens when information from the test set leaks into the training or validation process, invalidating performance estimates even if data leakage is subtle.

## Why It Matters
Once contamination occurs, test metrics no longer represent real-world performance.

## How It Works (Conceptually)
- Test data reused during tuning
- Hyperparameters optimized on test results
- Repeated evaluation biases results

## Minimal Python Example
```python
# Incorrect: tuning after seeing test results
best_model = select_using_test_set()
```


## Common Pitfalls

* Multiple test evaluations
* Manual inspection of test errors
* Reusing benchmarks

## Related Concepts

* Data Leakage
* Evaluation Metrics
* Reproducibility
* Benchmarking