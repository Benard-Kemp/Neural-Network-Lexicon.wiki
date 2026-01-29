# Padding and Stride

## Short Definition
Padding adds borders to inputs; stride controls kernel movement.

## Definition
Padding adds artificial borders to inputs, while stride determines how far the kernel moves at each step. Together, they control the spatial resolution and receptive field of convolutional layers.

Careful selection of padding and stride preserves important information while managing computational cost.

## Why It Matters
They determine output size and receptive field.

## How It Works (Conceptually)
- Padding preserves spatial size
- Stride reduces resolution
- Control feature extraction scale

## Minimal Python Example
```python
output_size = (input_size - kernel + 2*padding) // stride + 1
```

## Common Pitfalls

* Losing edge information
* Using large strides too early
* Miscalculating output dimensions

## Related Concepts

* Convolution
* CNN Architecture
* Feature Maps