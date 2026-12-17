<div align="center">

# Nio Labs

**Sovereign, ultra-lightweight local AI — from a 20MB Rust terminal agent and spatial command center to sub-10ms MicroLMs and browser-native WebGPU.**

Zero telemetry · Local-first · Open Source (MIT)

[NioCM (Command Center)](https://github.com/nio-labs/nio-cm) •
[NioLens (Screen-to-AI)](https://github.com/nio-labs/nio-lens) •
[NioAI (Terminal Agent)](https://github.com/nio-labs/nio) •
[NioXS (MicroLM Runtime)](https://github.com/nio-labs/nio-xs) •
[Web SDK](https://github.com/nio-labs/nio-web-sdk) •
[Web Demo](https://github.com/nio-labs/nio-web-demo)

</div>

---

## Start in 30 Seconds

| Product | What it is | Quick Start |
|---|---|---|
| **[NioCM](https://github.com/nio-labs/nio-cm)** | Multi-pane spatial agentic terminal & desktop orchestrator (Rust + Vue 3 + Tauri v2) | `curl -fsSL https://raw.githubusercontent.com/nio-labs/nio-cm/main/install.sh \| bash` |
| **[NioLens](https://github.com/nio-labs/nio-lens)** | Lightweight desktop screen-to-AI overlay powered by `Mink S`, `Mink` & CLI Agent Bridges | `npx @nio-labs/nio-lens` |
| **[NioAI (`nio`)](https://github.com/nio-labs/nio)** | Blazing-fast AI coding agent for the terminal (`<10ms` startup, ~20MB RAM, atomic `:undo`) | `npx @nio-labs/nio-ai` |
| **[NioXS (`nioxs`)](https://github.com/nio-labs/nio-xs)** | Native Rust MicroLM edge suite & OpenAI-compatible local gateway (`:7460`) | `npx @nio-labs/nio-xs` |
| **[Web SDK](https://github.com/nio-labs/nio-web-sdk)** | Run quantized 135M–7B `.gguf` models directly in the browser via WebGPU + WASM SIMD | `npm install @nio-labs/web-sdk` |

---

## How the Stack Fits Together

```mermaid
flowchart LR
    CM["NioCM\nSpatial Agentic Terminal"] --> NIO["NioAI (nio)\nTerminal Coding Agent"]
    NIO --> NIOXS["NioXS (nioxs :7460)\nLocal MicroLM Gateway"]
    WEB["@nio-labs/web-sdk\nWebGPU + WASM Browser Runner"] --> MODELS["nio-xs-models\nOrca · Mink · Owl · Rhino · Viper"]
    NIOXS --> MODELS
```

---

## Preview

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/nio-labs/nio-cm/main/docs/screenshots/workspace.png" alt="NioCM Workspace" />
      <br /><sub><b>NioCM</b> — 10-pane spatial agentic terminal &amp; file explorer</sub>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/nio-labs/nio-cm/main/docs/screenshots/fleet-runner.png" alt="NioCM Fleet Runner" />
      <br /><sub><b>NioCM Fleet Runner</b> — Multi-desk distributed agent orchestration</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/nio-labs/nio/main/screenshots/nio.png" alt="NioAI CLI" />
      <br /><sub><b>NioAI</b> — Inline CLI with fluid typewriter streaming</sub>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/nio-labs/nio/main/screenshots/tui.png" alt="NioAI TUI" />
      <br /><sub><b>NioAI TUI</b> — Full-screen themeable terminal interface</sub>
    </td>
  </tr>
</table>

---

## Ecosystem Map

### Flagship Apps
* **[nio-cm](https://github.com/nio-labs/nio-cm)** — Desktop & PWA agentic terminal with 10-pane spatial grid, worktree isolation, checkpoints, and voice prompt bar. ([Docs](https://nio-labs.github.io/nio-cm/))
* **[nio-lens](https://github.com/nio-labs/nio-lens)** — Standalone Tauri v2 screen-to-AI overlay with freeze-frame capture, local OCR, SQLite chat history, and `nio`/`agy`/`claude`/`codex`/`opencode`/`kilo` bridges.
* **[nio](https://github.com/nio-labs/nio)** — Zero-dependency Rust AI coding agent for macOS, Linux, Windows, and Termux.

### Runtimes, SDKs & Models
* **[nio-xs](https://github.com/nio-labs/nio-xs)** — Native Rust MicroLM runtime & OpenAI-compatible gateway for Aider, Cursor, Cline, OpenCode, and `nio`.
* **[nio-web-sdk](https://github.com/nio-labs/nio-web-sdk)** — Custom WebGPU WGSL runner + WASM SIMD fallback with OPFS caching, LoRA hot-swapping, and on-device episodic memory.
* **[nio-xs-models](https://github.com/nio-labs/nio-xs-models)** — GGUF weights, Owl folios, and HuggingFace release sync.

### Reference Demos
* **[nio-web-demo](https://github.com/nio-labs/nio-web-demo)** — Live browser demo powered by `@nio-labs/web-sdk`.
* **[nio-desktop-demo](https://github.com/nio-labs/nio-desktop-demo)** — Native Tauri v2 desktop reference app powered by `nioxs-sdk`.
