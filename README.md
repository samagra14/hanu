# Hanu

### Free intelligence for every phone on Earth.

---

There are 4 billion smartphone users in the world. Most of them will never pay $20/month for an AI assistant. Many of them don't have reliable internet. All of them deserve access to intelligence that helps them navigate their lives: understanding a medical prescription, translating a government form, helping their kid with homework, drafting a complaint letter.

Hanu is an open source AI assistant that runs entirely on your phone. No cloud. No subscription. No data leaves your device. It uses the best open source LLMs, quantized and optimized for mobile hardware, to give everyone a private, free, always-available thinking partner.

The name comes from Hanuman, who flew across an ocean and carried an entire mountain of Sanjeevani back so that healing could reach the one who needed it. He didn't gatekeep. He didn't charge. He carried what was needed to where it was needed. That's what this project does: carry intelligence to every phone, for free, for everyone.

---

## Why this matters

Cloud AI has a structural access problem. It requires three things most of the world doesn't reliably have: money, connectivity, and trust that their data won't be harvested. On-device inference removes all three barriers simultaneously.

The technology is ready. In early 2026, a 4B parameter model with reasoning distillation running in 4-bit quantization on a mid-range Android phone produces genuinely useful responses at interactive speeds. A 1.7B model runs on phones that cost Rs 10,000. The gap between "runs on device" and "actually helpful" has closed.

What's missing is the product. Someone needs to package this into an experience that a college student in Bhopal or a farmer in Guna can download from the Play Store and start using in under a minute.

---

## Architecture

### Model layer (the hard part)

Hanu auto-detects device capability and selects the best model that will run smoothly:

| Device tier | RAM | Model | Parameters | Quantization | Expected speed |
|---|---|---|---|---|---|
| Flagship (2024+) | 12GB+ | Qwen3 4B | 4B | Q4_K_M | 25-35 tok/s |
| Flagship (2024+) | 12GB+ | Qwen3.5 35B-A3B | 35B (3B active) | Q4_K_M | 15-25 tok/s |
| Mid-range | 6-8GB | Qwen3 1.7B | 1.7B | Q4_K_M | 30-45 tok/s |
| Budget | 3-4GB | Gemma 3 270M / MobileLLM-Flash 650M | 270M-650M | Q4_K_M | 40-60 tok/s |

The MoE play is the most exciting part. Qwen3's sparse models activate only a fraction of total parameters per token, which means you get the quality of a much larger model at the inference cost of a small one. On flagships with fast storage, streaming expert weights from flash memory into RAM (the "LLM in a Flash" pattern) could unlock 30B+ class models on phones.

**Runtime:** MNN (Alibaba's mobile inference engine) for Qwen models, Executorch for Meta models, llama.cpp as the universal fallback. The runtime selection is automatic based on which model is loaded.

**Model delivery:** Models are downloaded on first launch (or per-tier upgrade). Delta updates for model versions. Storage-aware download manager that respects the user's available space.

### UX layer (the solved part)

A clean chat interface. This is deliberately simple because the innovation is in the model layer, not the UI.

- Single conversation view with message history
- System prompt customization for power users
- Language auto-detection (the models handle 100+ languages natively)
- Voice input/output via platform APIs
- Conversation export

Copy liberally from existing open source chat UIs. The UX is not the moat. Availability is the moat.

### Platform layer

- **Android first.** This is where the next billion users are.
- **Kotlin/Compose** for the shell.
- **Model inference** runs in a background service with proper memory management.
- iOS via Swift/SwiftUI as a fast follow, leveraging Core ML and MLX for Apple Silicon optimization.

---

## Model compatibility matrix

Updated March 2026. This is the landscape of models that can run on-device:

### Sub-1B (budget phones, embedded)

| Model | Org | Params | Context | License | Notes |
|---|---|---|---|---|---|
| MobileLLM-Flash | Meta | 350M, 650M, 1.4B | 8K | MIT | Shallow-and-wide arch, skip-attention. 1.8x faster prefill vs LFM2. No custom kernels. |
| MobileLLM-R1/R1.5 | Meta | 140M, 360M, 950M | 2K | MIT | Reasoning distillation for mobile. 2-5x better reasoning vs models 2x the size. |
| Gemma 3 | Google | 270M, 1B | 128K | Gemma | 270M: 0.75% battery for 25 conversations on Pixel 9 Pro. |
| SmolLM2 | HuggingFace | 135M, 360M, 1.7B | 8K | Apache 2.0 | Trained on 11T tokens. Solid baseline. |
| Pareto-Q | Meta | 125M-1.5B | 4K | MIT | Quantization-aware training from scratch. Built for on-device. |

### 1-4B (mid-range to flagship)

| Model | Org | Params | Context | License | Notes |
|---|---|---|---|---|---|
| Qwen3 | Alibaba | 0.6B, 1.7B, 4B | 128K | Apache 2.0 | 4B rivals Qwen2.5-72B on reasoning. Thinking/non-thinking mode. |
| Qwen3.5 | Alibaba | 0.8B, 2B, 4B | 256K | Apache 2.0 | Native multimodal. Gated Delta Net + MoE. 201 languages. Feb 2026. |
| Phi-4 Mini | Microsoft | 3.8B | 128K | MIT | Strong reasoning and coding. Chain-of-thought variant available. |
| Llama 3.2 | Meta | 1B, 3B | 128K | Llama 3.2 | Large fine-tune ecosystem. Solid all-rounder. |
| SmolLM3 | HuggingFace | 3B | 8K | Apache 2.0 | Compact. Good for classification and light Q&A. |
| DeepSeek-R1 Distill | DeepSeek | 1.5B, 7B | 128K | MIT | Reasoning distilled from R1. 1.5B is the on-device sweet spot. |

### MoE (flagship, the future)

| Model | Org | Total / Active | Context | License | Notes |
|---|---|---|---|---|---|
| Qwen3 30B-A3B | Alibaba | 30B / 3B active | 128K | Apache 2.0 | Outperforms QwQ-32B. Runs on RTX 4090 at 196 tok/s. |
| Qwen3.5 35B-A3B | Alibaba | 35B / 3B active | 256K | Apache 2.0 | Multimodal MoE. Hybrid architecture. |
| Qwen3.5 122B-A10B | Alibaba | 122B / 10B active | 256K | Apache 2.0 | Needs expert offloading from storage. Future flagship play. |

---

## Roadmap

### Phase 0: Claim and capture (now)
- [x] Define the vision and architecture
- [x] Document model compatibility landscape
- [ ] Reserve name and domain

### Phase 1: Proof of concept (post Series A)
- [ ] Android app shell with Kotlin/Compose
- [ ] MNN integration for Qwen3 1.7B Q4
- [ ] Model download and storage management
- [ ] Basic chat interface
- [ ] Device capability detection and model auto-selection
- [ ] Performance benchmarks across 10 device tiers

### Phase 2: Usable product
- [ ] Multi-model support (swap between models)
- [ ] Voice input/output
- [ ] Conversation history and search
- [ ] Hindi, Tamil, Telugu, Bengali, Marathi language testing
- [ ] Offline-first architecture (works without any network after model download)
- [ ] Play Store launch (India first)

### Phase 3: Distribution
- [ ] iOS app
- [ ] SDK for other apps to embed Hanu as an intelligence layer
- [ ] OTA model updates with delta compression
- [ ] Community fine-tunes for regional languages and use cases
- [ ] Partnerships with device OEMs for pre-installation

---

## Design principles

1. **Availability over capability.** A model that runs on a Rs 10,000 phone matters more than one that benchmarks 5% higher on a flagship. Optimize for the floor, not the ceiling.

2. **Zero data exfiltration.** No telemetry, no analytics, no "anonymous" usage data. The phone is the server. Period.

3. **Model-agnostic.** The runtime layer supports any GGUF/MNN/Executorch model. As better models ship (and they will, monthly), users benefit automatically.

4. **Storage-respectful.** A 1.7B Q4 model is about 1GB. That's significant on a 32GB phone. Smart storage management, optional SD card offloading, and clear communication about space usage.

5. **Language-native.** Tested in Hindi, Tamil, Telugu, Bengali, Marathi, and other Indian languages from day one. The models support 100+ languages. The UX should too.

---

## The long view

On-device LLMs will follow the same trajectory as on-device cameras. In 2005, phone cameras were a joke. By 2015, they replaced point-and-shoots. By 2025, they rival DSLRs for most use cases. We're at the 2005 moment for on-device intelligence. The models will get better every quarter. The hardware will get faster. The quantization techniques will improve. What won't change is the fundamental architecture: inference on the device, data stays on the device, access is free.

Hanu is a bet that the best way to give intelligence to everyone is to put it in their pocket and never ask for anything in return.

---

## Contributing

This project is in the "staking the claim" phase. Active development begins post Series A. If you're excited about on-device LLMs and want to be part of this when it kicks off, star the repo and watch for updates.

For model benchmarking contributions (especially on Indian Android devices), open an issue.

---

## License

MIT

---

*Built with love for every human who deserves intelligence at their fingertips.*

*बुद्धिहीन तनु जानिके, सुमिरौं पवन कुमार। बल बुद्धि विद्या देहु मोहिं, हरहु कलेश विकार॥*
