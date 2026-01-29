# Saliency Maps

## Short Definition
Saliency maps highlight important input regions.

## Definition
Saliency maps visualize how sensitive a model’s output is to changes in each input feature. In vision tasks, they show which pixels most influence a prediction.

They are a basic but powerful interpretability tool.

## Why It Matters
Saliency maps help explain and debug model behavior.

## How It Works (Conceptually)
- Compute gradients w.r.t. inputs
- Measure sensitivity
- Visualize importance

## Minimal Python Example
```python
saliency = abs(gradient_wrt_input)
```


## Common Pitfalls

* Overinterpreting visualizations
* Ignoring noise sensitivity
* Treating maps as causal explanations

## Related Concepts

* Interpretability
* Gradients
* Feature Attribution