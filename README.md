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
|  SKETCHBOOK_08 // EMANSECIA · EMANSECIA LABS                      BR - UTC-3 |
+------------------------------------------------------------------------------+
|  builder   ::  Thiago Emanuel (@Emansecio) · Founder @ Emansecia             |
|  focus     ::  Native Systems, Local LLMs & AI Security                      |
|  research  ::  Anthropic CVP · OpenAI DaybreakBlue                           |
|  models    ::  37.8k+ GGUF downloads (30d) on Hugging Face (Emansecia Labs)  |
|  languages ::  Rust · Swift · Go · Python · C++ · TypeScript                 |
|  web       ::  emansecia.com · contato@emansecia.com                         |
+------------------------------------------------------------------------------+
```

I build fast local-first tools, native macOS apps, quantized open-weight models, and security tooling for LLM and agent systems. Beyond open-source releases, I develop proprietary security engineering software at [**Emansecia**](https://emansecia.com/), including **Hunt**, a multi-agent pentest platform built in Go with a SecRAG MCP server.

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
| [**Click**](https://github.com/Emansecio/Click) | `Swift 6.4` `Rust` | Native Apple Silicon macOS Computer Use engine with deterministic out-of-LLM `SafetyGate`, sandboxed XPC vision service, and zero-port CDP/MCP. |
| [**FastSearch**](https://github.com/Emansecio/FastSearch) | `Rust` | Sub-millisecond macOS Spotlight alternative with SOA indexing, menu bar UI, and Quick Look previews. |
| [**Orb**](https://github.com/Emansecio/Orb) | `Swift` | Native macOS assistants that converse with you and carry out tasks directly on your machine. |
| [**Slim**](https://github.com/Emansecio/Slim) & [**SlimDesktop**](https://github.com/Emansecio/SlimDesktop) | `Rust` | Coding-agent harness with CLI, TUI, native LSP, multi-provider routing, and desktop client. |
| [**Glide**](https://github.com/Emansecio/Glide) | `TypeScript` | AI browser agent inside the Chrome side panel with every action visible and interruptible. |
| [**OpenViral**](https://github.com/Emansecio/OpenViral) | `Python` `React` | Local vertical (9:16) clip generator built with FastAPI, React/Vite, FFmpeg, and AI pipelines. |
| [**Goals**](https://github.com/Emansecio/Goals) | `SwiftUI` | Daily task hub living quietly inside the MacBook notch. |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg">
    <img alt="" src="./assets/divider-light.svg" width="100%">
  </picture>
</p>

### Open Models & Local LLMs

Published under [**Emansecia Labs**](https://huggingface.co/Emansec) on Hugging Face, focused on high-throughput local inference, anti-overthinking surgery, refusal-geometry ablation, and surgical GGUF quantization for `llama.cpp`.

| Artifact | Type | Highlights |
| :--- | :--- | :--- |
| [**Inkling-2-Mini-Unbound-Fast-AntiOverthink-GGUF**](https://huggingface.co/Emansec/Inkling-2-Mini-Unbound-Fast-AntiOverthink-GGUF) | Model | `16.7k+` downloads · Anti-overthinking surgery, refusal-geometry ablation, RPO (`PROC_075`) & GGUF/NVFP4. |
| [**Muse-Glimmer-1.5-30B-Uncensored-GGUF**](https://huggingface.co/Emansec/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | Model | `9.2k+` downloads · Multimodal `Q8_0` GGUF + Vision/Video `mmproj-BF16` + `DFlash-2` drafter (`1M` ctx). |
| [**Qwen4-35B-A3B-Uncensored-AntiOverthink-GGUF**](https://huggingface.co/Emansec/Qwen4-35B-A3B-Uncensored-AntiOverthink-GGUF) | Model | `8.8k+` downloads · Low-KLD MPOA, `-97.1%` backtracks, hybrid `IQ4_XS-Q8Dense` (`144-228 tok/s` & `1M` ctx on 24 GB GPU). |
| [**Muse-Glimmer-1.5-Nano-IQ3X-SurgMix**](https://huggingface.co/Emansec/Muse-Glimmer-1.5-Nano-IQ3X-SurgMix) | Model | `1.7k+` downloads · `-54%` size (`12.68 GiB`), `30/30` on `bench30`, `1M` ctx + `DFlash-2` on 16-24 GB GPU. |
| [**DeepSeek-V4.1-Flash-1017-Uncensored-AntiOverthink-GSQ-RCO-GGUF**](https://huggingface.co/Emansec/DeepSeek-V4.1-Flash-1017-Uncensored-AntiOverthink-GSQ-RCO-GGUF) | Model | `1.1k+` downloads · `IQ2_XXS` GSQ-RCO + anti-overthinking control vector. |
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
| **Systems & Native** | `Rust` `Swift` `SwiftUI` `AppKit` `C++` `Go` `Tauri` `macOS Accessibility` `XPC` |
| **AI & Local LLMs** | `llama.cpp` `GGUF Quantization` `Post-Training` `MCP` `Python` `FastAPI` `AI Agents` |
| **Web & Extensions** | `TypeScript` `React` `Vite` `Chrome Extensions (MV3)` `HTML/CSS` |
| **Security & Research** | `Offensive Security` `Manual Pentesting` `Incident Response` `LLM & Agent Security` `Hunt (Go + SecRAG MCP)` |

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg">
  <img alt="Emansecia Labs footer" src="./assets/footer-light.svg" width="100%">
</picture>
