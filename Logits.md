# Logits

## Short Definition
Logits are raw, unnormalized model outputs.

## Definition
Logits are the values produced by a neural network before applying an activation function such as softmax or sigmoid. They represent relative confidence but are not probabilities themselves.

Many loss functions expect logits directly for numerical stability.

## Why It Matters
Understanding logits prevents incorrect probability handling.

## How It Works (Conceptually)
- Network outputs logits
- Activation converts logits to probabilities
- Loss operates on logits or probabilities

## Minimal Python Example
```python
logits = model(inputs)
```

## Common Pitfalls

* Treating logits as probabilities
* Applying softmax twice
* Mixing logits and probabilities inconsistently

## Related Concepts

* Softmax
* Loss Functions
* Output Layers