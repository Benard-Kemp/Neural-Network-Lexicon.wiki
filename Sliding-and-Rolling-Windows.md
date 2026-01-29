# Sliding and Rolling Windows

## Short Definition
Sliding windows convert time series into supervised learning samples.

## Definition
Sliding (or rolling) windows transform sequential data into fixed-size input–output pairs. A window of past observations is used to predict a future value or sequence.

This technique enables neural networks to process time series using standard architectures.

## Why It Matters
Most neural networks require fixed-size inputs.

## How It Works (Conceptually)
- Select a window of past values
- Shift window forward over time
- Generate many training samples

## Minimal Python Example
```python
X = series[i:i+window]
y = series[i+window]
```


## Common Pitfalls

* Choosing window sizes too small
* Overlapping leakage
* Ignoring long-term dependencies

## Related Concepts

* Time Series Forecasting
* Temporal Modeling
* Sequence Length