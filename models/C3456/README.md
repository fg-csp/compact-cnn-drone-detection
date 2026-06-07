# Model C3456

## Input / Output

| Tensor | Shape | Type |
|---|---|---|
| `input` | `[1, 1, 256, 256]` | float32 |
| `output` | `[1, 1]` | float32 |

---

### Layer-by-layer parameter table

| Layer | Type | In ch | Out ch | Kernel | Stride | Pad | Dilation | Weights | Bias | Params |
|---|---|---|---|---|---|---|---|---|---|---|
| `features.0` | Conv2d | 1 | 8 | 3×3 | 1 | 1 | 1 | 8×1×3×3 = 72 | 8 | **80** |
| `features.1` | ReLU | — | — | — | — | — | — | — | — | 0 |
| `features.2` | MaxPool2d | — | — | 2×2 | 2 | 0 | — | — | — | 0 |
| `features.3` | Conv2d | 8 | 16 | 3×3 | 1 | 1 | 1 | 16×8×3×3 = 1152 | 16 | **1,168** |
| `features.4` | ReLU | — | — | — | — | — | — | — | — | 0 |
| `features.5` | MaxPool2d | — | — | 2×2 | 2 | 0 | — | — | — | 0 |
| `features.6` | Conv2d | 16 | 32 | 3×3 | 1 | 1 | 1 | 32×16×3×3 = 4608 | 32 | **4,640** |
| `features.7` | ReLU | — | — | — | — | — | — | — | — | 0 |
| `features.8` | MaxPool2d | — | — | 2×2 | 2 | 0 | — | — | — | 0 |
| `features.9` | Conv2d | 32 | 64 | 3×3 | 1 | 1 | 1 | 64×32×3×3 = 18432 | 64 | **18,496** |
| `features.10` | ReLU | — | — | — | — | — | — | — | — | 0 |
| `features.11` | GlobalAvgPool | — | — | — | — | — | — | — | — | 0 |
| `classifier.0` | Flatten | — | — | — | — | — | — | — | — | 0 |
| `classifier.1` | Linear | 64 | 1 | — | — | — | — | 1×64 = 64 | 1 | **65** |

**Total trainable parameters: 24,449**

---

## Classification Threshold

```
score ≥ 0.9137  →  signal
score <  0.9137  →  other
```

| Threshold | TPR (Recall) | FPR |
|---|---|---|
| 0.9137 | 1.0000 | 0.0000 |

---

## Evaluation Results

### Metrics

| Metric | Value |
|---|---|
| Accuracy | 0.9998 |
| Precision (signal) | 0.9997 |
| Recall (signal) | 1.0000 |
| F1-score | 0.9998 |
| ROC-AUC | 1.0000 |

### Confusion Matrix

| | Predicted: other | Predicted: signal |
|---|---|---|
| **Actual: other** | 3087 | 0 |
| **Actual: signal** | 1 | 2300 |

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
| Total runtime | 2.657 s |
| Average latency | 0.489 ms / sample |
| Throughput | 2,028 img/sec |
| Memory delta | 0.21 MB |
