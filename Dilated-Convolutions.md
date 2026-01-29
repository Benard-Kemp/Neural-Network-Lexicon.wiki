# Dilated Convolutions

## Short Definition
Dilated convolutions expand receptive fields efficiently.

## Definition
Dilated convolutions introduce gaps between kernel elements, allowing the receptive field to grow without increasing parameter count. This captures long-range dependencies while maintaining resolution.

They are commonly used in segmentation and audio tasks.

## Why It Matters
Dilated convolutions balance context and efficiency.

## How It Works (Conceptually)
- Insert gaps between kernel elements
- Expand coverage
- Preserve spatial resolution

## Minimal Python Example
```python
index = i + dilation * k
```


## Common Pitfalls

* Creating gridding artifacts
* Using excessive dilation
* Combining poorly with pooling

## Related Concepts

* Receptive Field
* CNNs
* Architecture Design