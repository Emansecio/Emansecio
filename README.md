<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.png">
  <img alt="Thiago Emanuel - Systems, Local LLMs & AI Security" src="./assets/banner-light.png" width="100%">
</picture>

<p align="center">
  <a href="https://emansecia.com/"><strong>Emansecia</strong></a> &nbsp;&middot;&nbsp; <a href="https://huggingface.co/Emansec"><strong>Hugging Face</strong></a> &nbsp;&middot;&nbsp; <a href="https://www.linkedin.com/in/thiagovelsa/"><strong>LinkedIn</strong></a> &nbsp;&middot;&nbsp; <a href="https://github.com/Emansecio"><strong>GitHub</strong></a> &nbsp;&middot;&nbsp; <a href="mailto:contato@emansecia.com"><strong>Email</strong></a>
</p>

```text
+------------------------------------------------------------------------------+
|  EMANSECIA // EMANSECIA LABS                                      BR - UTC-3 |
+------------------------------------------------------------------------------+
|  builder   ::  Thiago Emanuel (@Emansecio) · Founder @ Emansecia             |
|  focus     ::  Native Systems, Local LLMs & AI Security                      |
|  research  ::  Anthropic CVP · OpenAI DaybreakBlue                           |
|  models    ::  38.3k+ GGUF downloads (30d) across 7 releases on Hugging Face |
|  languages ::  Rust · Swift · Go · Python · C++ · CUDA · TypeScript · Kotlin |
|  web       ::  emansecia.com · contato@emansecia.com                         |
+------------------------------------------------------------------------------+
```

I build fast local-first tools, native macOS/Android apps, quantized open-weight models, zero-requantization post-training pipelines, and security tooling for LLM and agent systems. Beyond open-source releases, I develop proprietary security engineering software at [**Emansecia**](https://emansecia.com/), including **Hunt** (`1,368+` commits, multi-agent pentest platform in Go + Next.js 16 + SecRAG MCP), **Rustfall** (Rust + CoreML voice Computer Use), **Conselho** (5-pillar epistemic multi-agent council with Seatbelt sandbox pool), **Gravata** (Tauri/Rust legal assistant), and the production web platform [**Agenda Guerra & Lopes**](https://agenda-guerra-lopes.pages.dev).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg">
    <img alt="" src="./assets/divider-light.svg" width="100%">
  </picture>
</p>

### Selected Projects

| Project | Stack | What it does |
| :--- | :--- | :--- |
| [**v-browser**](https://github.com/Emansecio/v-browser) | `JavaScript` `MCP` | Lightweight 26.9 MB native headless browser (macOS Apple Silicon & Linux) built specifically for AI agents with native MCP. |
| [**Click**](https://github.com/Emansecio/Click) | `Swift 6.4` `Rust` | Native Apple Silicon macOS Computer Use engine with deterministic out-of-LLM `SafetyGate`, sandboxed XPC vision service, and zero-port CDP/MCP. |
| [**FastSearch**](https://github.com/Emansecio/FastSearch) | `Rust` | Sub-millisecond (0.4-2 ms) macOS Spotlight alternative indexing 1.28M+ items in 66 MB RAM (SOA + SIMD + FSEvents + Quick Look). |
| [**Slim**](https://github.com/Emansecio/Slim) & [**SlimDesktop**](https://github.com/Emansecio/SlimDesktop) | `Rust` | Coding-agent harness with CLI, TUI, native LSP, finish gates, multi-provider routing, session compaction, and desktop client. |
| [**Orb**](https://github.com/Emansecio/Orb) | `Swift` | Native macOS autonomous AI assistants with per-agent models, folders, memory, permissions, and 3,900+ automated tests. |
| [**QuipVoice**](https://github.com/Emansecio/QuipVoice) & [**HexDroid**](https://github.com/Emansecio/HexDroid) | `Obj-C` `Kotlin` `Rust` | 100% offline streaming voice dictation for Apple Silicon macOS and Android (ARM64 SIMD JNI + TinyASR + Silero VAD). |
| [**Glide**](https://github.com/Emansecio/Glide) | `TypeScript` | AI browser agent inside the Chrome side panel with every action visible and interruptible. |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg">
    <img alt="" src="./assets/divider-light.svg" width="100%">
  </picture>
</p>

### Open Models & Local LLMs

Published under [**Emansecia Labs**](https://huggingface.co/Emansec) on Hugging Face (**38.3k+ downloads in 30 days across 7 releases + 1 dataset**), focused on mechanistic interpretability, zero-requantization BF16 MLA fine-tuning, anti-overthinking surgery, refusal-geometry Low-KLD ablation, and surgical GGUF quantization for `llama.cpp`.

| Artifact | Type | Highlights |
| :--- | :--- | :--- |
| [**Muse-Glimmer-1.5-30B-Uncensored-GGUF**](https://huggingface.co/Emansec/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | Model | `15.9k+` dl/30d · Multimodal `Q8_0` GGUF + Vision/Video `mmproj-BF16` + `DFlash-2` drafter (`1M` ctx). |
| [**Qwen4-35B-A3B-Uncensored-AntiOverthink-GGUF**](https://huggingface.co/Emansec/Qwen4-35B-A3B-Uncensored-AntiOverthink-GGUF) | Model | `12.2k+` dl/30d · 40-layer/10,240-expert audit, Low-KLD MPOA (`0/20` XSTest FP), `-97.1%` backtracks, `144-228 tok/s` & `1M` ctx on 24 GB GPU. |
| [**Inkling-2-Mini-Unbound-Fast-AntiOverthink-GGUF**](https://huggingface.co/Emansec/Inkling-2-Mini-Unbound-Fast-AntiOverthink-GGUF) | Model | `5.6k+` dl/30d (`16.7k+` launch peak) · Anti-overthinking surgery, directional ablation, on-policy RPO (`PROC_075`), GGUF/NVFP4 & R5 IQ3 (15 GiB T4). |
| [**Muse-Glimmer-1.5-Nano-IQ3X-SurgMix**](https://huggingface.co/Emansec/Muse-Glimmer-1.5-Nano-IQ3X-SurgMix) | Model | `1.9k+` dl/30d · `-54%` size (`12.68 GiB`), `30/30` on `bench30`, `1M` ctx + `DFlash-2` on 16-24 GB GPU. |
| [**Hy4.1-Flash-Horizon-86G-SurgMix-GGUF**](https://huggingface.co/Emansec/Hy4.1-Flash-Horizon-86G-SurgMix-GGUF) | Model | `1.7k+` dl in 4d · 512-expert MoE running at `256K-500K` ctx on single 80-96 GB GPU (`4/4 Pass @ 500K`, `PPL 5.4352`). |
| [**Hy4.1-Flash-GSQ-RCO-Q3_K_S-AgentFT-GGUF**](https://huggingface.co/Emansec/Hy4.1-Flash-GSQ-RCO-Q3_K_S-AgentFT-GGUF) | Model | New · Zero-requantization BF16 zero-noise merge on 64 MLA tensors (`blk.17..32`, `r=16`), keeping all 512 MoE experts 100% untouched. |
| [**DeepSeek-V4.1-Flash-1017-Uncensored-AntiOverthink-GSQ-RCO-GGUF**](https://huggingface.co/Emansec/DeepSeek-V4.1-Flash-1017-Uncensored-AntiOverthink-GSQ-RCO-GGUF) | Model | `IQ2_XXS` (2.0 bpw) GSQ-RCO + anti-overthinking control vector in upstream `llama.cpp` layout. |
| [**inkling2-minimal-harness-data**](https://huggingface.co/datasets/Emansec/inkling2-minimal-harness-data) | Dataset | Minimal evaluation and harness dataset for local model verification. |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg">
    <img alt="" src="./assets/divider-light.svg" width="100%">
  </picture>
</p>

### Capabilities & Stack

| Domain | Core Tools & Practices |
| :--- | :--- |
| **Systems & Native** | `Rust` `Swift` `SwiftUI` `AppKit` `C++` `CUDA` `Go` `Kotlin` `ARM64 SIMD/JNI` `Tauri 2` `CoreML` `XPC` |
| **AI & Local LLMs** | `PyTorch` `llama.cpp` `GGUF Quantization` `Post-Training` `Mechanistic Interpretability` `MCP` `Python` `FastAPI` `AI Agents` |
| **Web & Extensions** | `TypeScript` `React` `Next.js` `Vite` `Chrome Extensions (MV3)` `HTML/CSS` |
| **Security & Research** | `Anthropic CVP` `OpenAI DaybreakBlue` `AI Safety & Evals` `Red Teaming` `Seatbelt / App Sandbox` `Hunt (Go + SecRAG MCP)` |

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg">
  <img alt="Emansecia Labs footer" src="./assets/footer-light.svg" width="100%">
</picture>
