# Loss Function

## Short Definition
A loss function measures how wrong a model’s predictions are.

## Why It Matters
The loss function defines what “learning” means for the network.

## How It Works (Conceptually)
- Compare prediction with target
- Produce a scalar error value
- Lower loss = better model

## Minimal Python Example
```python
def mean_squared_error(y_true, y_pred):
    return (y_true - y_pred) ** 2
```

## Common Pitfalls

* Using the wrong loss for the task
* Confusing loss with accuracy
* Ignoring loss scale

## Related Concepts

* [Gradient Descent](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Gradient-Descent)
* [Backpropagation](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Backpropagation)
* Optimization

