# Distribution Shift

## Short Definition
Distribution shift occurs when training and deployment data differ.

## Definition
Distribution shift refers to a mismatch between the data distribution used for training a model and the data encountered during inference. When this assumption is violated, model performance can degrade significantly.

Distribution shift is unavoidable in many real-world systems and must be monitored.

## Why It Matters
Most models assume that future data resembles past data. When this assumption fails, predictions become unreliable even if the model was trained correctly.

Distribution shift is completing independent of overfitting.

## How It Works (Conceptually)
- Training data reflects one distribution
- Deployment data follows another
- Learned patterns no longer apply consistently

Common causes include time, user behavior, environment, and policy changes.

## Minimal Python Example
```python
train_mean = 0.2
deploy_mean = 1.8  # distribution has shifted
```


## Common Pitfalls

* Assuming test data represents production
* Ignoring temporal effects
* Failing to monitor deployed models
* Confusing distribution shift with noise

## Related Concepts

* Generalization
* Out-of-Distribution Detection
* Model Monitoring
* Concept Drift

