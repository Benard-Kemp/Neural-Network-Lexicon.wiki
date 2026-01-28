# Convolution Operation

## Short Definition
Convolution applies a small filter across an input to extract local patterns.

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