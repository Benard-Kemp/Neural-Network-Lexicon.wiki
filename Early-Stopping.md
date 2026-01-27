 Early Stopping

## Short Definition
Early stopping halts training when validation performance stops improving.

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