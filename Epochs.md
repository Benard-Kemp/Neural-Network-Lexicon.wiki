# Epochs

## Short Definition
An epoch is one full pass over the entire training dataset.

## Definition
During training, data is processed repeatedly over multiple epochs. Each epoch allows the model to refine its parameters based on the entire dataset.

Learning typically improves gradually across epochs until convergence or overfitting occurs.


## Why It Matters
Training progresses over epochs, not single updates.

## How It Works (Conceptually)
- Data is processed repeatedly
- Parameters improve gradually
- Overfitting can occur

## Minimal Python Example
```python
for epoch in range(epochs):
    train()
```


## Common Pitfalls

* Training too long
* Confusing epochs with iterations
* Ignoring validation loss

## Related Concepts

* [Overfitting](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Overfitting)
* Batches
* [Training Loop](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Training-Loop)