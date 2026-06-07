# Model C4455

## Input / Output

| Tensor | Shape | Type |
|---|---|---|
| `input` | `[1, 1, 256, 256]` | float32 |
| `output` | `[1, 1]` | float32 |

---

### Layer-by-layer parameter table

| Layer | Type | In ch | Out ch | Kernel | Stride | Pad | Dilation | Weights | Bias | Params |
|---|---|---|---|---|---|---|---|---|---|---|
| `features.0` | Conv2d | 1 | 16 | 3×3 | 1 | 1 | 1 | 16×1×3×3 = 144 | 16 | **160** |
| `features.1` | ReLU | — | — | — | — | — | — | — | — | 0 |
| `features.2` | MaxPool2d | — | — | 2×2 | 2 | 0 | — | — | — | 0 |
| `features.3` | Conv2d | 16 | 16 | 3×3 | 1 | 1 | 1 | 16×16×3×3 = 2304 | 16 | **2,320** |
| `features.4` | ReLU | — | — | — | — | — | — | — | — | 0 |
| `features.5` | MaxPool2d | — | — | 2×2 | 2 | 0 | — | — | — | 0 |
| `features.6` | Conv2d | 16 | 32 | 3×3 | 1 | 1 | 1 | 32×16×3×3 = 4608 | 32 | **4,640** |
| `features.7` | ReLU | — | — | — | — | — | — | — | — | 0 |
| `features.8` | MaxPool2d | — | — | 2×2 | 2 | 0 | — | — | — | 0 |
| `features.9` | Conv2d | 32 | 32 | 3×3 | 1 | 1 | 1 | 32×32×3×3 = 9216 | 32 | **9,248** |
| `features.10` | ReLU | — | — | — | — | — | — | — | — | 0 |
| `features.11` | GlobalAvgPool | — | — | — | — | — | — | — | — | 0 |
| `classifier.0` | Flatten | — | — | — | — | — | — | — | — | 0 |
| `classifier.1` | Linear | 32 | 1 | — | — | — | — | 1×32 = 32 | 1 | **33** |

**Total trainable parameters: 16,401**

---

## Classification Threshold

```
score ≥ 0.7764  →  signal
score <  0.7764  →  other
```

| Threshold | TPR (Recall) | FPR |
|---|---|---|
| 0.7764 | 1.0000 | 0.0000 |

---

## Evaluation Results

### Metrics

| Metric | Value |
|---|---|
| Accuracy | 1.0000 |
| Precision (signal) | 1.0000 |
| Recall (signal) | 1.0000 |
| F1-score | 1.0000 |
| ROC-AUC | 1.0000 |

### Confusion Matrix

| | Predicted: other | Predicted: signal |
|---|---|---|
| **Actual: other** | 3087 | 0 |
| **Actual: signal** | 0 | 2301 |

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
| Total runtime | 3.236 s |
| Average latency | 0.598 ms / sample |
| Throughput | 1,664 img/sec |
| Memory delta | 0.04 MB |
