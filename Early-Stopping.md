 Early Stopping

## Short Definition
Early stopping halts training when validation performance stops improving.

## Definition
Early stopping is a training control technique that stops optimization once the model’s performance on validation data stops improving. Rather than training for a fixed number of epochs, the process is terminated based on observed generalization behavior.

This prevents the model from continuing to fit noise in the training data.

## Why It Matters
It prevents overfitting without modifying the model architecture.

## How It Works (Conceptually)
- Monitor validation loss
- Stop training when loss increases for several epochs
- Keep the best-performing model state

## Minimal Python Example
```python
if val_loss > best_loss:
    patience_counter += 1
```


## Common Pitfalls

* Stopping too early
* Monitoring training loss instead of validation loss
* Using too small a patience value

## Related Concepts

* Overfitting
* Validation Set
* Training Loop