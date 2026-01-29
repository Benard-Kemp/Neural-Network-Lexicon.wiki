# Convolution Operation

## Short Definition
Convolution applies a small filter across an input to extract local patterns.

## Definition
The convolution operation slides a small matrix (kernel) across an input and computes weighted sums at each position. This allows the network to detect local patterns such as edges or textures while reusing the same parameters everywhere.

Convolution is the fundamental building block of CNNs.

## Why It Matters
It enables efficient feature extraction with shared parameters.

## How It Works (Conceptually)
- Slide a kernel over the input
- Compute weighted sums
- Produce a feature map

## Minimal Python Example
```python
output[i] = sum(input_patch * kernel)
```


## Common Pitfalls

* Confusing convolution with correlation
* Misunderstanding padding
* Ignoring stride effects

## Related Concepts

* CNNs
* Kernels
* Feature Maps