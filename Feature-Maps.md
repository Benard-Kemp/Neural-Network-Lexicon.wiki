# Feature Maps

## Short Definition
Feature maps are the outputs of convolution operations.

## Why It Matters
They represent detected features across spatial locations.

## How It Works (Conceptually)
- Each kernel produces one feature map
- Deeper layers build higher-level maps

## Minimal Python Example
```python
feature_map = convolve(input, kernel)
```


## Common Pitfalls

* Misinterpreting feature maps as images
* Ignoring dimensionality growth
* Forgetting normalization

## Related Concepts

* CNNs
* Convolution
* Pooling