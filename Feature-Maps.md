# Feature Maps

## Short Definition
Feature maps are the outputs of convolution operations.

## Definition
A feature map represents where and how strongly a particular pattern appears in the input. Each convolution kernel produces one feature map, highlighting the presence of the learned feature across spatial locations.

As networks deepen, feature maps become increasingly abstract.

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

* [CNNs](https://github.com/Benard-Kemp/Neural-Network-Lexicon/wiki/Convolutional-Neural-Networks)
* Convolution
* Pooling