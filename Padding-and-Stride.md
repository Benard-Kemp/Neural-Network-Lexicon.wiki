# Padding and Stride

## Short Definition
Padding adds borders to inputs; stride controls kernel movement.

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