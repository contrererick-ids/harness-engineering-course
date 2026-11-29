# Module 18 — Solutions

## 03 · Block Quantization (Reference)

```python
import numpy as np
def quantize_absmax(w: np.ndarray, bits: int = 4, block: int = 64):
    flat = w.reshape(-1, block)
    qmax = 2 ** (bits - 1) - 1
    scale = np.abs(flat).max(axis=1, keepdims=True) / qmax
    q = np.clip(np.round(flat / scale), -qmax - 1, qmax).astype(np.int8)
    return q, scale
def dequantize(q, scale, shape): return (q * scale).reshape(shape)

W = np.random.randn(4096, 4096).astype(np.float32)
for bits in (8, 4):
    for block in (32, 128, 1024):
        q, s = quantize_absmax(W, bits, block)
        print(bits, block, np.mean((W - dequantize(q, s, W.shape)) ** 2))
```

Expected: the error grows as the bit width drops and as the block size grows (one outlier inflates the scale for more weights).

## 07 · Example Estimate

RTX 4050 Laptop (6 GB, ~192 GB/s), Qwen2.5-7B Q4_K_M (~4.7 GB): ceiling ≈ 192/4.7 ≈ 41 tok/s; expected ~25–32 tok/s if it fits fully on the GPU with a modest context. With a 16k context, the KV cache (28 layers × 4 KV heads × 128 head dim × 2 × 2 bytes ≈ 57 KB/token → ~0.9 GB) may push it past 6 GB and force partial offload, unless you quantize the KV cache or reduce the context.
