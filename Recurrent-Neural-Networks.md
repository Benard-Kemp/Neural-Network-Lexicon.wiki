# Recurrent Neural Networks (RNNs)

## Short Definition
Recurrent neural networks process sequential data by maintaining internal state.

## Definition
Recurrent neural networks (RNNs) are designed to handle ordered data by carrying information forward through time. Unlike feedforward networks, RNNs reuse the same parameters at each time step and maintain a hidden state that summarizes past inputs.

This allows RNNs to model temporal dependencies in sequences such as text, audio, or time series.

## Why It Matters
Many real-world problems involve order and context, which standard feedforward networks cannot capture.

## How It Works (Conceptually)
- Process inputs one step at a time
- Update a hidden state
- Use the hidden state to influence future outputs

## Minimal Python Example
```python
state = update(state, input_t)
```


## Common Pitfalls

* Vanishing gradients
* Forgetting sequence length limits
* Treating RNNs as stateless models

## Related Concepts

* Sequence Models
* LSTM
* GRU

