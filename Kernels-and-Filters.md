# Kernels and Filters

## Short Definition
Kernels (or filters) are small matrices that detect specific patterns in data.

## Definition
Kernels (also called filters) are learnable parameter matrices used in convolution operations. Each kernel specializes in detecting a particular visual pattern, such as vertical edges, corners, or textures.

During training, kernels adapt automatically to the most useful features for the task.


## Why It Matters
They determine what features a CNN learns.

## How It Works (Conceptually)
- Each kernel learns one pattern
- Multiple kernels capture diverse features
- Learned during training

## Minimal Python Example
```python
kernel = [[1, 0], [0, -1]]
```


## Common Pitfalls

* Using too many kernels
* Assuming kernels are hand-designed
* Ignoring kernel size impact

## Related Concepts

* Convolution
* Feature Extraction
* CNN Layers