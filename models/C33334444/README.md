# Model C33334444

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
| `features.3` | Conv2d | 8 | 8 | 3×3 | 1 | 1 | 1 | 8×8×3×3 = 576 | 8 | **584** |
| `features.4` | ReLU | — | — | — | — | — | — | — | — | 0 |
| `features.5` | MaxPool2d | — | — | 2×2 | 2 | 0 | — | — | — | 0 |
| `features.6` | Conv2d | 8 | 8 | 3×3 | 1 | 1 | 1 | 8×8×3×3 = 576 | 8 | **584** |
| `features.7` | ReLU | — | — | — | — | — | — | — | — | 0 |
| `features.8` | MaxPool2d | — | — | 2×2 | 2 | 0 | — | — | — | 0 |
| `features.9` | Conv2d | 8 | 8 | 3×3 | 1 | 1 | 1 | 8×8×3×3 = 576 | 8 | **584** |
| `features.10` | ReLU | — | — | — | — | — | — | — | — | 0 |
| `features.11` | MaxPool2d | — | — | 2×2 | 2 | 0 | — | — | — | 0 |
| `features.12` | Conv2d | 8 | 16 | 3×3 | 1 | 1 | 1 | 16×8×3×3 = 1152 | 16 | **1,168** |
| `features.13` | ReLU | — | — | — | — | — | — | — | — | 0 |
| `features.14` | MaxPool2d | — | — | 2×2 | 2 | 0 | — | — | — | 0 |
| `features.15` | Conv2d | 16 | 16 | 3×3 | 1 | 1 | 1 | 16×16×3×3 = 2304 | 16 | **2,320** |
| `features.16` | ReLU | — | — | — | — | — | — | — | — | 0 |
| `features.17` | MaxPool2d | — | — | 2×2 | 2 | 0 | — | — | — | 0 |
| `features.18` | Conv2d | 16 | 16 | 3×3 | 1 | 1 | 1 | 16×16×3×3 = 2304 | 16 | **2,320** |
| `features.19` | ReLU | — | — | — | — | — | — | — | — | 0 |
| `features.20` | MaxPool2d | — | — | 2×2 | 2 | 0 | — | — | — | 0 |
| `features.21` | Conv2d | 16 | 16 | 3×3 | 1 | 1 | 1 | 16×16×3×3 = 2304 | 16 | **2,320** |
| `features.22` | ReLU | — | — | — | — | — | — | — | — | 0 |
| `features.23` | GlobalAvgPool | — | — | — | — | — | — | — | — | 0 |
| `classifier.0` | Flatten | — | — | — | — | — | — | — | — | 0 |
| `classifier.1` | Linear | 16 | 1 | — | — | — | — | 1×16 = 16 | 1 | **17** |

**Total trainable parameters: 9,977**

---

## Classification Threshold

```
score ≥ 0.6705  →  signal
score <  0.6705  →  other
```

| Threshold | TPR (Recall) | FPR |
|---|---|---|
| 0.6705 | 0.9997 | 0.0000 |

---

## Evaluation Results

### Metrics

| Metric | Value |
|---|---|
| Accuracy | 0.9998 |
| Precision (signal) | 1.0000 |
| Recall (signal) | 0.9997 |
| F1-score | 0.9998 |
| ROC-AUC | 1.0000 |

### Confusion Matrix

| | Predicted: other | Predicted: signal |
|---|---|---|
| **Actual: other** | 3086 | 1 |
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
| Total runtime | 1.543 s |
| Average latency | 0.284 ms / sample |
| Throughput | 3,491 img/sec |
| Memory delta | 0.14 MB |
