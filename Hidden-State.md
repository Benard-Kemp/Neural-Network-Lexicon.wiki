# Hidden State

## Short Definition
The hidden state stores information about past inputs in a sequence.

## Definition
The hidden state is the internal memory of a recurrent neural network. At each time step, it is updated based on the current input and the previous hidden state, allowing information to persist across the sequence.

The hidden state acts as a compressed summary of everything the network has seen so far.

## Why It Matters
Without a hidden state, RNNs would lose all temporal context.

## How It Works (Conceptually)
- Combine current input with previous state
- Apply learned transformations
- Produce a new state

## Minimal Python Example
```python
state = f(state, input_t)
```


## Common Pitfalls

* Assuming hidden state stores everything perfectly
* Ignoring state initialization
* Letting state grow unstable

## Related Concepts

* RNNs
* Long-Term Dependencies
* Gradient Flow