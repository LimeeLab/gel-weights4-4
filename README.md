# Converted model weights (4B), part 4 of 4

w24.bin to w31.bin: weights of Qwen3.5-4B rearranged into raw GPU texture data, for loading at runtime. All 32 blocks from the four parts are needed.

- Source model: [Qwen/Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B), Copyright 2026 Alibaba Cloud, Apache License 2.0 (see `LICENSE`).
- 4-bit quantisation: [unsloth/Qwen3.5-4B-GGUF](https://huggingface.co/unsloth/Qwen3.5-4B-GGUF), file `Qwen3.5-4B-Q4_K_S.gguf`, Apache License 2.0.
- **Modified:** the text part only, rearranged into texture layout for [ShaderGPT](https://gitlab.com/lox9973/ShaderGPT) shaders and cut into blocks. Checksums are in `SHA256SUMS`.

This is an unofficial conversion. It is not affiliated with or endorsed by Alibaba Cloud or Unsloth.
