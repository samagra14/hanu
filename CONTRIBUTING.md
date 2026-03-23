# Contributing to Hanu

Hanu is currently in the "claim and capture" phase. Active development begins after the founding team's primary venture reaches its next milestone.

## How you can help right now

### Device benchmarking (most needed)

If you have an Android phone commonly used in India, Southeast Asia, or Africa, we need benchmarks. Run any of the target models via llama.cpp or MNN and report:

- Device name and chipset
- RAM (total and free)
- Model name, size, and quantization level
- Tokens per second (decode)
- Time to first token (prefill)
- Subjective usability: does it feel interactive?

Open an issue with the title `[Benchmark] {Device} - {Model}` and include the numbers.

### Model evaluation

Test small models (sub-4B) on practical tasks that matter for the target audience:

- Translating between Hindi/regional languages and English
- Explaining medical prescriptions in simple language
- Helping with school homework in Hindi medium
- Drafting formal letters (RTI applications, complaints, applications)
- Summarizing government scheme documents

Report which models handle these well and which fall apart. Quality on Indian language tasks is the critical evaluation axis.

### Runtime integration research

If you have experience with MNN, Executorch, or MediaPipe LLM inference on Android, share your findings. Gotchas, performance tips, memory management patterns, all of it.

## When active development begins

We'll need help with:

- Android app development (Kotlin/Compose)
- iOS app development (Swift/SwiftUI)
- Model optimization and quantization
- UX design for low-literacy users
- Regional language testing and evaluation
- Device compatibility testing at scale

Star the repo and watch for the call.

## Code of conduct

Be kind. Build for everyone. That's it.

