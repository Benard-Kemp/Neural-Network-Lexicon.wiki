# Sequence-to-Sequence Models

## Short Definition
Sequence-to-sequence models map one sequence to another.

## Definition
Sequence-to-sequence (seq2seq) models transform an input sequence into an output sequence of potentially different length. They are commonly used in translation, summarization, and speech recognition.

Modern seq2seq models rely heavily on attention mechanisms.

## Why It Matters
Many tasks require flexible input–output mappings.

## How It Works (Conceptually)
- Encode input sequence
- Decode output sequence
- Use attention for alignment

## Minimal Python Example
```python
output = decoder(encoder(inputs))
```


## Common Pitfalls

* Ignoring alignment issues
* Overusing basic RNN encoders
* Forgetting attention mechanisms

## Related Concepts

* Attention
* Encoder–Decoder Architecture
* Transformers