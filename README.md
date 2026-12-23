<p align="center">
  <img src="assets/banner.png" alt="Samuele Pittore — Local AI systems, CPU inference, measured not hyped" width="100%">
</p>

# Samuele Pittore

Master's student at **Politecnico di Milano** (BSc in Artificial Intelligence, University of Pavia),
based in Lecco, Italy. I build and measure **local AI systems**: a home cluster running
large models on small, GPU-less hardware, with every claim backed by a benchmark I can rerun.

## Merged upstream

Small, tested patches to projects I run, reviewed and merged by their maintainers (9 direct merges so far):

- **[ikawrakow/ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp)** — four merged fixes: Granite `residual_scale` placement ([#3227](https://github.com/ikawrakow/ik_llama.cpp/pull/3227)), Qwen4 fused indexer top-k gating on flash attention ([#3245](https://github.com/ikawrakow/ik_llama.cpp/pull/3245)), DeepSeek4 sliding-window key visibility after raw-K padding ([#3252](https://github.com/ikawrakow/ik_llama.cpp/pull/3252)), and WebUI kept thoughts sent as `reasoning_content` ([#3256](https://github.com/ikawrakow/ik_llama.cpp/pull/3256)).
- **[prometheus/graphite_exporter](https://github.com/prometheus/graphite_exporter)** — [#390](https://github.com/prometheus/graphite_exporter/pull/390): drop invalid tag names instead of panicking at scrape time.
- **[mozilla/sccache](https://github.com/mozilla/sccache)** — [#3157](https://github.com/mozilla/sccache/pull/3157): hash MSVC `/showIncludes` output into the cache key, so header changes correctly invalidate cached compilations.
- **[containers/ansible-podman-collections](https://github.com/containers/ansible-podman-collections)** — [#1089](https://github.com/containers/ansible-podman-collections/pull/1089): honour `quadlet_filename` in `podman_containers`, including integration-test coverage for the quadlet scenarios.
- **[trustyai-explainability/llama-stack-provider-trustyai-garak](https://github.com/trustyai-explainability/llama-stack-provider-trustyai-garak)** — [#238](https://github.com/trustyai-explainability/llama-stack-provider-trustyai-garak/pull/238): run garak through the adapter interpreter with safe-path flag, so a working-directory module cannot shadow the real package.
- **[mozilla/rhino](https://github.com/mozilla/rhino)** — [#2706](https://github.com/mozilla/rhino/pull/2706): throw a `TypeError` when the `Reflect.construct` arguments list is not an object.

Landed via a maintainer integration train (authorship retained, not a direct merge of my PR):

- **[redhat-et/ripwire](https://github.com/redhat-et/ripwire)** — [#1078](https://github.com/redhat-et/ripwire/pull/1078) (count Go grouped parameters correctly) landed in main as part of the maintainer's combined train [#1084](https://github.com/redhat-et/ripwire/pull/1084).

Approved in review, awaiting merge:

- **[podman-container-tools/buildah](https://github.com/podman-container-tools/buildah)** — [#7292](https://github.com/podman-container-tools/buildah/pull/7292): add `login` and `logout` to bash completion.
- **[podman-desktop/podman-desktop](https://github.com/podman-desktop/podman-desktop)** — [#20648](https://github.com/podman-desktop/podman-desktop/pull/20648): engine-aware container filtering.

Current focus: the Red Hat ecosystem (Ansible, Podman and OpenShift-adjacent tooling) alongside local AI systems and CPU inference. Flagship project: [Qwen4-35B-A3B-abliterated-CPU32GB-GGUF](https://github.com/samupitto/Qwen4-35B-A3B-abliterated-CPU32GB-GGUF), a mixed-precision GGUF build for CPU-only inference within 32 GB of RAM.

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

