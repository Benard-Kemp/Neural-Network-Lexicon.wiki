# Teacher Forcing

## Short Definition
Teacher forcing feeds true outputs back into sequence models during training.

## Definition
Teacher forcing is a training technique for sequence models where the ground-truth output from the previous step is used as input for the next step, rather than the model’s own prediction.

This stabilizes and accelerates training but introduces a mismatch between training and inference behavior.

## Why It Matters
Teacher forcing improves convergence for sequence-to-sequence models.

## How It Works (Conceptually)
- Use true outputs during training
- Switch to predictions during inference
- Balance exposure bias

## Minimal Python Example
```python
next_input = true_output
```


## Common Pitfalls

* Over-reliance on teacher forcing
* Ignoring inference mismatch
* Not annealing teacher forcing

## Related Concepts

* Sequence-to-Sequence Models
* Exposure Bias
* Training Strategies