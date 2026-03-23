i# Model selection guide

This document tracks the on-device LLM landscape and Hanu's model selection logic.

Last updated: March 2026

## Device detection and model routing

The core challenge is matching the right model to the right device without the user thinking about it. Hanu detects three things at startup:

1. **Available RAM** (total and free at inference time)
2. **Chipset family** (Snapdragon, MediaTek, Exynos, Tensor, Apple Silicon) to determine NPU/GPU availability
3. **Available storage** for model download

Based on these signals, the app routes to one of four tiers:

```
if available_ram >= 10GB && storage >= 4GB:
    tier = FLAGSHIP       # Qwen3 4B or MoE models
elif available_ram >= 5GB && storage >= 2GB:
    tier = MID_RANGE      # Qwen3 1.7B
elif available_ram >= 3GB && storage >= 1GB:
    tier = BUDGET          # MobileLLM-Flash 650M or Gemma 270M
else:
    tier = MINIMAL         # MobileLLM-R1 360M or Pareto-Q 350M
```

Users can override this manually, but the default should work for 90% of cases.

## Quantization strategy

The standard deployment recipe has converged across the industry:

- **Training precision:** FP16/BF16
- **Deployment precision:** Q4_K_M (4-bit with k-quant medium, the sweet spot between quality and size)
- **Fallback:** Q3_K_S for extremely constrained devices

4-bit quantization via AWQ or GPTQ preserves most model quality with 4x memory reduction. For Hanu's target models, the quality degradation from FP16 to Q4_K_M is typically under 2% on standard benchmarks.

**Memory estimation formula:**
```
RAM needed ≈ (params_in_billions × 0.5 GB) + 0.5 GB overhead
```

So a 1.7B Q4 model needs roughly 1.35 GB of RAM, and a 4B Q4 model needs about 2.5 GB.

## Runtime selection

| Model family | Primary runtime | Fallback | Notes |
|---|---|---|---|
| Qwen3/3.5 | MNN | llama.cpp | MNN is Alibaba's mobile engine, optimized for Qwen architectures |
| MobileLLM-Flash | Executorch | llama.cpp | Meta's mobile runtime, designed for MobileLLM arch |
| Gemma 3 | MediaPipe | llama.cpp | Google's runtime, optimized for Tensor chips |
| Phi-4 | ONNX Runtime Mobile | llama.cpp | Microsoft's runtime |
| Any GGUF | llama.cpp | - | Universal fallback, works everywhere |

llama.cpp is the universal fallback because it runs on any ARM CPU without specialized kernels. Performance is 10-30% lower than specialized runtimes, but compatibility is 100%.

## Key technical insight: memory bandwidth is the bottleneck

Decode-time inference (generating tokens one at a time) is memory-bandwidth bound. The model weights must stream through memory for every single token generated. This means:

- NPU TOPS numbers are mostly irrelevant for autoregressive decoding
- What matters is memory bandwidth (GB/s)
- Flagship phones (LPDDR5X) get 50-80 GB/s
- Budget phones (LPDDR4X) get 25-35 GB/s

This is why architecture matters as much as parameter count. MobileLLM-Flash's shallow-and-wide design with skip-attention reduces the amount of data that needs to stream per token, yielding real speedups even on the same hardware.

## MoE models: the future of on-device

Mixture of Experts models are the most promising direction for on-device because they decouple total knowledge (all parameters) from per-token compute (active parameters).

Qwen3 30B-A3B has 30 billion parameters total but activates only 3 billion per token. The quality approaches a dense 30B model while the inference cost is closer to a 3B model.

The catch: all 30B parameters still need to be stored somewhere. On a phone, that's roughly 15GB in Q4. Two strategies:

1. **Full load:** For 12GB+ RAM devices, load the entire model. Active parameters fit in fast memory, inactive experts get paged.
2. **Flash offloading:** Store model on flash storage (UFS 4.0 on modern phones gets 4+ GB/s read). Stream expert weights from storage into RAM on demand. This is the "LLM in a Flash" pattern from Apple's research.

Flash offloading is the key unlock for getting frontier-quality models onto phones. It trades storage speed for RAM, and modern phone storage is fast enough to make this viable.

## Benchmarking protocol

Every model that ships in Hanu should be benchmarked on:

1. **Time to first token** (prefill latency)
2. **Tokens per second** (decode speed)
3. **Memory footprint** (peak RSS during inference)
4. **Battery drain** (% per 100 generated tokens)
5. **Quality** (subset of MT-Bench for conversational, GSM8K for reasoning)

Benchmarks should be collected on at least these reference devices:

| Category | Device | Chipset | RAM | Storage |
|---|---|---|---|---|
| Flagship | Samsung S24 Ultra | Snapdragon 8 Gen 3 | 12GB | UFS 4.0 |
| Flagship | Pixel 9 Pro | Tensor G4 | 16GB | UFS 3.1 |
| Mid-range | Samsung A55 | Exynos 1480 | 8GB | UFS 2.2 |
| Budget | Redmi Note 13 | Snapdragon 685 | 4GB | UFS 2.2 |
| Budget | Samsung A15 | MediaTek Helio G99 | 4GB | eMMC 5.1 |

India-specific devices are prioritized because that's the launch market.
