# Long Short-Term Memory (LSTM)

## Short Definition
LSTM networks are RNNs designed to handle long-term dependencies.

## Definition
Long Short-Term Memory (LSTM) networks introduce gating mechanisms that control what information is stored, forgotten, or exposed at each time step. These gates allow LSTMs to preserve important signals over long sequences.

LSTMs were a major breakthrough in sequence modeling before attention-based models.

## Why It Matters
LSTMs significantly reduce vanishing gradient problems in RNNs.

## How It Works (Conceptually)
- Input gate controls new information
- Forget gate removes irrelevant information
- Output gate exposes relevant state

## Minimal Python Example
```python
state = forget * state + input * candidate
```


## Common Pitfalls

* Treating LSTMs as simple RNNs
* Overusing LSTMs when simpler models suffice
* Ignoring computational cost

## Related Concepts

* RNNs
* GRU
* Long-Term Dependencies