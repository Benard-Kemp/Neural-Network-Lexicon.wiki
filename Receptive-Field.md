# Receptive Field

## Short Definition
The receptive field is the input region affecting a neuron.

## Definition
The receptive field describes how much of the input influences a particular neuron’s activation. In CNNs, receptive fields grow with depth as layers stack and combine information.

Larger receptive fields allow neurons to capture broader context.

## Why It Matters
Receptive field size determines how much context the model can use.

## How It Works (Conceptually)
- Determined by kernel size, stride, and depth
- Increases across layers
- Can be expanded via dilation

## Minimal Python Example
```python
receptive_field += kernel_size - 1
```


## Common Pitfalls

* Assuming larger is always better
* Ignoring effective receptive field
* Overlooking dilation

## Related Concepts

* CNNs
* Padding and Stride
* Dilated Convolutions