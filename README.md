<p align="center">
  <img src="assets/banner.png" alt="Samuele Pittore — Local AI systems, CPU inference, measured not hyped" width="100%">
</p>

# Samuele Pittore

Master's student at **Politecnico di Milano** (BSc in Artificial Intelligence, University of Pavia),
based in Lecco, Italy. I build and measure **local AI systems**: a home cluster running
large models on small, GPU-less hardware, with every claim backed by a benchmark I can rerun.

## What I'm working on

- **CPU-only LLM inference** — mixed-precision GGUF quantization, kernel-level tuning and
  honest speed/quality accounting (tok/s with workload, wattage and quality gates, never bare numbers).
- **A home AI cluster** — four heterogeneous nodes (mini-PC, Strix Halo workstation, laptops)
  orchestrated over Tailscale/SSH for local models, agent lanes and overnight batch work.
- **Open-source contributions** — small, tested, reviewable patches to projects I actually run.
- **Hype vs. measured** — cloning trending AI tools, installing them from zero, running real
  tasks and publishing what actually happened, failures included.

## Featured projects

| Project | What it is |
|---|---|
| [Qwen4-35B-A3B-abliterated-CPU32GB-GGUF](https://github.com/samupitto/Qwen4-35B-A3B-abliterated-CPU32GB-GGUF) | Mixed-precision GGUF of a 35B MoE model for CPU-only inference on 32 GB RAM: ik_llama patch, run scripts, measured results. Weights on [Hugging Face](https://huggingface.co/samupitto/Qwen4-35B-A3B-abliterated-CPU32GB-GGUF). |
| [trending-ai-tools-benchmark](https://github.com/samupitto/trending-ai-tools-benchmark) | Honest benchmarks of trending AI tools, skills and harnesses: install-from-zero timing, identical tasks, claim vs. measured verdicts. |
| [Clinical-Trial-Search-Engine](https://github.com/samupitto/Clinical-Trial-Search-Engine) | Information-retrieval pipeline for clinical-trial search, evaluated on the TREC 2021 Clinical Trials track. |
| [HotelsSentiments](https://github.com/samupitto/HotelsSentiments) | Multi-task neural network (BiLSTM + tabular branches) jointly predicting hotel-review sentiment and score, stratified 5-fold CV. |

## Open-source contributions

Recent pull requests to projects in my stack, each with reproduction, minimal diff and tests:

- **Jellyfin** — [#18975](https://github.com/jellyfin/jellyfin/pull/18975) (AvailableOptions defaults), [#18977](https://github.com/jellyfin/jellyfin/pull/18977) (read-only plugin manifest handling)
- **llama.cpp** — Gemma4 grammar key ordering, preset parsing
- **ik_llama.cpp** — Granite residual-scale fix

## Stack

`Python` · `C/C++` · `C#/.NET` · `llama.cpp / GGUF` · `Ollama` · `PyTorch` · `TensorFlow/Keras` ·
`Linux` · `Tailscale` · `Docker` · agent harnesses (Claude Code, Codex, Pi)

## Elsewhere

- Hugging Face: [samupitto](https://huggingface.co/samupitto)
- GitHub: [@samupitto](https://github.com/samupitto)

---

*Measured, not hyped: if a number is on this page, there is a script that reproduces it.*
