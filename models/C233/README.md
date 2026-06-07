# Model C233

## Input / Output

| Tensor | Shape | Type |
|---|---|---|
| `input` | `[1, 1, 256, 256]` | float32 |
| `output` | `[1, 1]` | float32 |

---

### Layer-by-layer parameter table

| Layer | Type | In ch | Out ch | Kernel | Stride | Pad | Dilation | Weights | Bias | Params |
|---|---|---|---|---|---|---|---|---|---|---|
| `features.0` | Conv2d | 1 | 4 | 3×3 | 1 | 1 | 1 | 4×1×3×3 = 36 | 4 | **40** |
| `features.1` | ReLU | — | — | — | — | — | — | — | — | 0 |
| `features.2` | MaxPool2d | — | — | 2×2 | 2 | 0 | — | — | — | 0 |
| `features.3` | Conv2d | 4 | 8 | 3×3 | 1 | 1 | 1 | 8×4×3×3 = 288 | 8 | **296** |
| `features.4` | ReLU | — | — | — | — | — | — | — | — | 0 |
| `features.5` | MaxPool2d | — | — | 2×2 | 2 | 0 | — | — | — | 0 |
| `features.6` | Conv2d | 8 | 8 | 3×3 | 1 | 1 | 1 | 8×8×3×3 = 576 | 8 | **584** |
| `features.7` | ReLU | — | — | — | — | — | — | — | — | 0 |
| `features.8` | GlobalAvgPool | — | — | — | — | — | — | — | — | 0 |
| `classifier.0` | Flatten | — | — | — | — | — | — | — | — | 0 |
| `classifier.1` | Linear | 8 | 1 | — | — | — | — | 1×8 = 8 | 1 | **9** |

**Total trainable parameters: 929**

---

## Classification Threshold

```
score ≥ 0.5976  →  signal
score <  0.5976  →  other
```

| Threshold | TPR (Recall) | FPR |
|---|---|---|
| 0.5976 | 0.9987 | 0.0004 |

---

## Evaluation Results

### Metrics

| Metric | Value |
|---|---|
| Accuracy | 0.9987 |
| Precision (signal) | 0.9990 |
| Recall (signal) | 0.9987 |
| F1-score | 0.9989 |
| ROC-AUC | 1.0000 |

### Confusion Matrix

| | Predicted: other | Predicted: signal |
|---|---|---|
| **Actual: other** | 3083 | 4 |
| **Actual: signal** | 3 | 2298 |

### Per-class report

| Class | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| other | 1.00 | 1.00 | 1.00 | 2301 |
| signal | 1.00 | 1.00 | 1.00 | 3087 |

---

## Benchmark

| Metric | Value |
|---|---|
| Dataset samples | 5,388 |
| Total runtime | 2.094 s |
| Average latency | 0.384 ms / sample |
| Throughput | 2,572 img/sec |
| Memory delta | 0.48 MB |
