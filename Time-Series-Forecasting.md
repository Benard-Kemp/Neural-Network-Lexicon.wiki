# Time Series Forecasting

## Short Definition
Time series forecasting predicts future values from past observations.

## Definition
Time series forecasting models learn patterns from temporally ordered data to predict future outcomes. Unlike general supervised learning, forecasting must respect temporal order and avoid using future information.

Neural networks can model trends, seasonality, and complex temporal dependencies when designed correctly.

## Why It Matters
Forecasting is critical in finance, operations, energy, and monitoring systems.

## How It Works (Conceptually)
- Use historical data as input
- Preserve temporal order
- Predict future time steps

## Minimal Python Example
```python
prediction = model(past_values)
```


## Common Pitfalls

* Data leakage from the future
* Ignoring seasonality
* Treating time as independent samples

## Related Concepts

* Temporal Modeling
* Sequence Models
* Rolling Windows