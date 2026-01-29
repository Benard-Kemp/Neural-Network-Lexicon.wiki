# Long-Term Dependencies

## Short Definition
Long-term dependencies describe relationships across distant sequence elements.

## Definition
Long-term dependencies occur when predictions depend on information far back in a sequence. Standard RNNs struggle with these dependencies because gradients weaken as they propagate through many time steps.

Specialized architectures were developed to address this limitation.

## Why It Matters
Many language and time-series tasks require remembering distant context.

## How It Works (Conceptually)
- Information must persist across many steps
- Gradients must remain stable
- Memory mechanisms help retain signals

## Minimal Python Example
```python
# distant input influences current output
```


## Common Pitfalls

* Expecting basic RNNs to handle long sequences
* Ignoring gradient decay
* Using insufficient memory mechanisms

## Related Concepts

* LSTM
* GRU
* Vanishing Gradients