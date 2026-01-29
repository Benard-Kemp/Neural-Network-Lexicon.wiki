# Adversarial Examples

## Short Definition
Adversarial examples are inputs designed to fool models.

## Definition
Adversarial examples are carefully crafted inputs that appear normal to humans but cause incorrect predictions. They exploit sensitivity in high-dimensional decision boundaries.

Even highly accurate models can be vulnerable to adversarial attacks.

## Why It Matters
Adversarial weaknesses pose safety and security risks.

## How It Works (Conceptually)
- Add targeted perturbations
- Exploit gradient information
- Cause misclassification

## Minimal Python Example
```python
x_adv = x + epsilon * sign(gradient)
```


## Common Pitfalls

* Assuming attacks are unrealistic
* Ignoring robustness evaluation
* Overfitting defenses to specific attacks

## Related Concepts

* Robustness
* Gradients
* Security