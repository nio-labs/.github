# Contributing to Nio Labs

Thanks for your interest in contributing to **Nio Labs**!

## Where to Contribute

| Area | Repository | Stack |
|---|---|---|
| Desktop & PWA Agentic Terminal | [`nio-cm`](https://github.com/nio-labs/nio-cm) | Rust (`axum`, `portable-pty`) + Vue 3 + Tauri v2 |
| Terminal Coding Agent | [`nio`](https://github.com/nio-labs/nio) | Rust |
| MicroLM Edge Runtime & Gateway | [`nio-xs`](https://github.com/nio-labs/nio-xs) | Rust + Zig |
| Browser WebGPU + WASM SDK | [`nio-web-sdk`](https://github.com/nio-labs/nio-web-sdk) | TypeScript + WGSL |
| Model Catalog & Weights | [`nio-xs-models`](https://github.com/nio-labs/nio-xs-models) | GGUF / HuggingFace |

## Getting Started

1. Fork the target repository and create a feature branch from `main`.
2. Run the project's local checks before opening a PR:
   - **Rust crates:** `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`
   - **TypeScript / Vue:** `npm run typecheck` / `pnpm test` / `pnpm build`
3. Keep PRs focused and include a clear summary of what changed and how it was tested.

## Questions & Ideas

Have a question, showcase, or feature idea? Start a thread in **Discussions** or open an issue using the repository's templates.
