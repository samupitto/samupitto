<p align="center">
  <img src="assets/banner.png" alt="Samuele Pittore, Local AI systems, CPU inference, measured not hyped" width="100%">
</p>

# Samuele Pittore

**High-performance computing · local AI systems · CPU inference, measured, not hyped.**

BSc in Artificial Intelligence, **110/110 cum laude** (University of Pavia).
Master's student in High Performance Computing at **Politecnico di Milano**,
specialising in compute-cluster management and multi-agent workflows, based
in Lecco, Italy.
I work as a consultant on AI-assisted software delivery, and I build a home
AI cluster that runs large models and agent workloads on small, GPU-less
hardware. Every number I publish comes with the workload, the hardware and a
way to rerun it.

## Merged upstream

Tested patches to projects I run, reviewed and merged by their maintainers, **75 direct merges across 16 upstream repositories** so far, plus one landed
via a maintainer integration train. Median merged diff is 292 changed lines, 55 of 75 changed at least 75 lines, and 31 of 75 changed at least 400 lines.
Formal review appears on 35 of 75, with approval on 31 of 75. The top two
repositories still account for 53 of 75, so current work prioritises broader
repository coverage and complete fix-class sweeps over micro-PR volume.

| Repository | Merged PRs |
|---|---:|
| [google/vrooom](https://github.com/google/vrooom) | 38 |
| [ikawrakow/ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp) | 15 |
| [lucid-softworks/lumen](https://github.com/lucid-softworks/lumen) | 6 |
| [infinispan/infinispan](https://github.com/infinispan/infinispan) | 1 |
| [containers/ansible-podman-collections](https://github.com/containers/ansible-podman-collections) | 1 |
| [mozilla/sccache](https://github.com/mozilla/sccache) | 1 |
| [mozilla/rhino](https://github.com/mozilla/rhino) | 1 |
| [prometheus/graphite_exporter](https://github.com/prometheus/graphite_exporter) | 1 |
| [trustyai-explainability/llama-stack-provider-trustyai-garak](https://github.com/trustyai-explainability/llama-stack-provider-trustyai-garak) | 1 |
| [SVG-Edit/svgedit](https://github.com/SVG-Edit/svgedit) | 2 |
| [redhat-et/ripwire](https://github.com/redhat-et/ripwire) | 2 |
| [openemr/openemr](https://github.com/openemr/openemr) | 2 |
| [NVIDIA/cudf](https://github.com/NVIDIA/cudf) | 1 |
| [podman-desktop/podman-desktop](https://github.com/podman-desktop/podman-desktop) | 1 |
| [MarlinFirmware/Marlin](https://github.com/MarlinFirmware/Marlin) | 1 |
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | 1 |
| **Total** | **75** |

- **[google/vrooom](https://github.com/google/vrooom)**, **38 merged PRs** in
  the experimental google/vrooom CPU-only Vulkan 1.4 driver (Rust; not an officially supported Google product), spanning SIMD raster/texture
  paths, robustness2, dynamic state and descriptor handling, pipeline-cache
  correctness, primitive-restart statistics, `VK_KHR_shader_untyped_pointers`
  ([#59](https://github.com/google/vrooom/pull/59)), width-aware carry/borrow
  ([#65](https://github.com/google/vrooom/pull/65)), format-feature coherence
  ([#73](https://github.com/google/vrooom/pull/73)), helper-write classification
  through loaded pointers ([#81](https://github.com/google/vrooom/pull/81)), dynamic `colorWriteMask`
  ([#82](https://github.com/google/vrooom/pull/82)), clipped-polygon
  LINE/POINT edges ([#64](https://github.com/google/vrooom/pull/64)), external-format feature coherence
  ([#71](https://github.com/google/vrooom/pull/71)), quad-swizzle texture
  fast paths ([#72](https://github.com/google/vrooom/pull/72)), and signed
  8/16-bit GLSL integer ops
  ([#84](https://github.com/google/vrooom/pull/84)), inherited queries for
  secondary command buffers ([#86](https://github.com/google/vrooom/pull/86)), suppressing helper-invocation writes through GLSL `Modf`/`Frexp` pointers
  ([#90](https://github.com/google/vrooom/pull/90)), and dynamic
  `sampleMask`/`alphaToCoverageEnable`/`alphaToOneEnable`
  ([#93](https://github.com/google/vrooom/pull/93)), `VK_EXT_multi_draw`
  ([#87](https://github.com/google/vrooom/pull/87)), a contributor change map
  and feature-wiring checklist ([#88](https://github.com/google/vrooom/pull/88)), `VK_KHR_shader_clock` ([#89](https://github.com/google/vrooom/pull/89)), and
  `VK_EXT_color_write_enable` ([#92](https://github.com/google/vrooom/pull/92)), plus recent JIT and raster correctness work on binary16 rounding
  ([#106](https://github.com/google/vrooom/pull/106)), SNORM channel bytes
  ([#107](https://github.com/google/vrooom/pull/107)), nested-loop lane exits
  ([#104](https://github.com/google/vrooom/pull/104)), and 8/16-bit integer
  normalisation ([#105](https://github.com/google/vrooom/pull/105), [#110](https://github.com/google/vrooom/pull/110)).
- **[ikawrakow/ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp)**, fifteen merged fixes and features:
  Granite `residual_scale` placement ([#3227](https://github.com/ikawrakow/ik_llama.cpp/pull/3227)),
  Qwen4 fused indexer top-k gating on flash attention ([#3245](https://github.com/ikawrakow/ik_llama.cpp/pull/3245)),
  DeepSeek4 sliding-window key visibility after raw-K padding ([#3252](https://github.com/ikawrakow/ik_llama.cpp/pull/3252)),
  WebUI kept thoughts sent as `reasoning_content` ([#3256](https://github.com/ikawrakow/ik_llama.cpp/pull/3256)),
  Llama 4 chunked-attention marker not used as a flash-attention window ([#3312](https://github.com/ikawrakow/ik_llama.cpp/pull/3312)),
  Jinja float formatting with all digits ([#3321](https://github.com/ikawrakow/ik_llama.cpp/pull/3321)),
  phi-4/Yandex chat templates ([#3328](https://github.com/ikawrakow/ik_llama.cpp/pull/3328)),
  prompt-logging verbosity controls ([#3337](https://github.com/ikawrakow/ik_llama.cpp/pull/3337), [#3339](https://github.com/ikawrakow/ik_llama.cpp/pull/3339)), a bounded
  speculative suffix tree ([#3362](https://github.com/ikawrakow/ik_llama.cpp/pull/3362)),
  grammar-parse failure returning `nullptr` instead of unconstrained sampling
  ([#3365](https://github.com/ikawrakow/ik_llama.cpp/pull/3365)), and a
  `/metrics.json` endpoint ([#3367](https://github.com/ikawrakow/ik_llama.cpp/pull/3367)),
  JSON-schema integer bounds in grammar conversion
  ([#3364](https://github.com/ikawrakow/ik_llama.cpp/pull/3364)),
  and regex shorthand escapes in JSON-schema `pattern`
  ([#3368](https://github.com/ikawrakow/ik_llama.cpp/pull/3368)).
- **[infinispan/infinispan](https://github.com/infinispan/infinispan)**, [#18866](https://github.com/infinispan/infinispan/pull/18866):
  `vectorDim`, `vectorNorm` and `vectorDot` functions for the Ickle query language
  with fuzz testing.
- **[containers/ansible-podman-collections](https://github.com/containers/ansible-podman-collections)**, [#1089](https://github.com/containers/ansible-podman-collections/pull/1089):
  honour `quadlet_filename` in `podman_containers`, with integration-test coverage.
- **[mozilla/sccache](https://github.com/mozilla/sccache)**, [#3157](https://github.com/mozilla/sccache/pull/3157):
  hash MSVC `/showIncludes` output into the cache key, so header changes correctly
  invalidate cached compilations.
- **[mozilla/rhino](https://github.com/mozilla/rhino)**, [#2706](https://github.com/mozilla/rhino/pull/2706):
  throw a `TypeError` when the `Reflect.construct` arguments list is not an object.
- **[prometheus/graphite_exporter](https://github.com/prometheus/graphite_exporter)**, [#390](https://github.com/prometheus/graphite_exporter/pull/390):
  drop invalid tag names instead of panicking at scrape time.
- **[trustyai-explainability/llama-stack-provider-trustyai-garak](https://github.com/trustyai-explainability/llama-stack-provider-trustyai-garak)**, [#238](https://github.com/trustyai-explainability/llama-stack-provider-trustyai-garak/pull/238):
  run garak through the adapter's interpreter with a safe-path flag, so a
  working-directory module cannot shadow the real package.

- **[SVG-Edit/svgedit](https://github.com/SVG-Edit/svgedit)**, two merged fixes:
  preserve form and inline HTML elements in `foreignObject` when opening a
  drawing ([#1304](https://github.com/SVG-Edit/svgedit/pull/1304)), and keep a
  single written `rotate()` when summing top-bar angle transforms
  ([#1528](https://github.com/SVG-Edit/svgedit/pull/1528)).
- **[lucid-softworks/lumen](https://github.com/lucid-softworks/lumen)**, six merged
  Node-compatibility changes, including `ServerResponse` informational and
  trailer methods ([#1421](https://github.com/lucid-softworks/lumen/pull/1421)), constructors callable without `new`
  ([#1426](https://github.com/lucid-softworks/lumen/pull/1426)), `Writable`
  end-state properties ([#1432](https://github.com/lucid-softworks/lumen/pull/1432)), rejected chunks after headers are sent
  ([#1427](https://github.com/lucid-softworks/lumen/pull/1427)), socket attach and
  detach methods ([#1407](https://github.com/lucid-softworks/lumen/pull/1407)), and
  rejected-chunk recovery coverage
  ([#1545](https://github.com/lucid-softworks/lumen/pull/1545)).
- **[openemr/openemr](https://github.com/openemr/openemr)**, two merged fixes:
  show GAD-7 answers in the encounter summary
  ([#16630](https://github.com/openemr/openemr/pull/16630)), and open 276 files
  with error information while marking rejected segments
  ([#17115](https://github.com/openemr/openemr/pull/17115)).
- **[NVIDIA/cudf](https://github.com/NVIDIA/cudf)**, [#26454](https://github.com/NVIDIA/cudf/pull/26454): preserve column order when
  fusing streaming `over()` selections.
- **[podman-desktop/podman-desktop](https://github.com/podman-desktop/podman-desktop)**, [#20648](https://github.com/podman-desktop/podman-desktop/pull/20648): create a
  pod from containers on the engine hosting them.
- **[MarlinFirmware/Marlin](https://github.com/MarlinFirmware/Marlin)**, [#29180](https://github.com/MarlinFirmware/Marlin/pull/29180): abort `G28`
  homing on an `M410` quickstop.
- **[Thysrael/Horizon](https://github.com/Thysrael/Horizon)**, [#529](https://github.com/Thysrael/Horizon/pull/529): keep full Hacker News URLs
  for shortened links.
- **[redhat-et/ripwire](https://github.com/redhat-et/ripwire)**, [#1114](https://github.com/redhat-et/ripwire/pull/1114):
  reclaim a killed run's extracted tree once its owner is provably gone; and
  [#1115](https://github.com/redhat-et/ripwire/pull/1115): gate the near-miss
  candidate walk on up to 8 workers, byte-identical output.

Landed via a maintainer integration train (authorship retained, not a direct
merge of my PR):

- **[redhat-et/ripwire](https://github.com/redhat-et/ripwire)**, [#1078](https://github.com/redhat-et/ripwire/pull/1078)
  (count Go grouped parameters correctly) landed in main as part of the
  maintainer's combined train [#1084](https://github.com/redhat-et/ripwire/pull/1084).

## How I contribute

I run my contributions through **SwarmAttack**, my personal AI/computer cluster run locally, heterogeneous home
nodes orchestrated over Tailscale/SSH, with model lanes for scouting, patching
and verification. The cluster does the legwork; the standards below are mine, and I review and test what ships under my name.

- **Claim-first.** Before patching I check for twin/duplicate work, read the
  repo's `CONTRIBUTING`, templates and AI/disclosure/sign-off policies, and
  claim the issue the way the project prescribes. No claim, no patch.
- **Reproduce first.** A failing test or a measured profile before the fix, the same test green after it. Performance work ships with before/after
  numbers, workload and hardware stated, never bare figures.
- **Mutation-guided hunting ("parasites").** I mutate code paths and rerun the
  test suite: surviving mutants mark untested behaviour. Each survivor is then
  verified by hand, a real bug becomes a patch with a regression test, a
  coverage gap alone gets discarded.
- **Deterministic gate.** Nothing is pushed unless it passes a fixed checklist:
  policy/CLA/DCO compliance, scoped diff, tests actually run, unverified parts
  declared in the PR body.
- **Substantial, reviewable diffs.** One complete fix class per PR, tests
  included, no unrelated topics, padding, or drive-by reformatting. If a maintainer asks for changes, I resolve them, rebase, tests, docs, changelog, rather than opening a replacement PR.
- **Pacing and respect for maintainers.** Paced per repo, with a hard stop
  on any maintainer volume or style signal. Credibility over count.
- **Honest disclosure.** Where a project asks, I disclose AI assistance:
  "Implementation may be generated by SwarmAttack, personal AI/computer cluster run locally. I defined tests, reviewed and I take responsibility for this PR. @samupitto" Where a
  project requires human-written text, I write it myself. I never fake
  authorship.

## What I'm working on

- **CPU-only LLM inference**, mixed-precision GGUF quantization, kernel-level
  tuning (SIMD, attention paths) and honest speed/quality accounting:
  tok/s with workload, wattage and quality gates.
- **A home AI cluster**, heterogeneous nodes (mini-PCs, a Strix Halo
  workstation, laptops, an EPYC build in progress) run as one pool for local
  models, agent lanes and overnight batch work.
- **SketchPatch.AI**, sketch on your running localhost app, preview the change
  live, and let a coding agent apply it as a reviewable patch; opt-in
  multiplayer sharing for stakeholder sessions.
- **Hype vs. measured**, cloning trending AI tools, installing them from zero, running real tasks and publishing what actually happened, failures included.

## Featured projects

| Project | What it is |
|---|---|
| [SketchPatch.AI](https://github.com/samupitto/SketchPatch.AI) | Chrome extension + local receiver: annotate a running localhost page, get a live preview in seconds, apply as a git patch with undo. Opt-in multiplayer guest sessions. |
| [Qwen4-35B-A3B-abliterated-CPU32GB-GGUF](https://github.com/samupitto/Qwen4-35B-A3B-abliterated-CPU32GB-GGUF) | Mixed-precision GGUF of a 35B MoE model for CPU-only inference on 32 GB RAM: ik_llama patch, run scripts, measured results. Weights on [Hugging Face](https://huggingface.co/samupitto/Qwen4-35B-A3B-abliterated-CPU32GB-GGUF). |
| [trending-ai-tools-benchmark](https://github.com/samupitto/trending-ai-tools-benchmark) | Honest benchmarks of trending AI tools, skills and harnesses: install-from-zero timing, identical tasks, claim vs. measured verdicts. |
| [once-bitten](https://github.com/samupitto/once-bitten) | Correct your agent once: corrections compiled into deterministic 0-token checks that block the same mistake from shipping again. Benchmark: 10/10 real corrections converted to valid checks (block the bad fixture, pass the fixed one). |
| [batchgate](https://github.com/samupitto/batchgate) | Start cheap, escalate only when a real check fails, quality first, no escalation cap. Batch gated tasks (measured -49..-63% tokens on Claude Code, agy and Codex), local aggregate gate-recalc, and replicated long-task stack at -81.3% cost / -75.3% makespan pooled (n=16, quality 16/16). |
| [anti-slop-prompt-transformer](https://github.com/samupitto/anti-slop-prompt-transformer) | Domain-aware anti-slop prompt compiler: scoped terminology, negative constraints, verification gate. |

## Skills

- **Systems & performance:** C/C++, Rust, SIMD (AVX2/NEON), Vulkan, profiling, quantization, llama.cpp/GGUF internals
- **AI/ML:** Python, PyTorch, TensorFlow/Keras, information retrieval, LLM
  serving and evaluation on constrained hardware
- **Platforms:** Linux, containers (Podman/Docker), Ansible, Tailscale, distributed home-cluster orchestration, CI
- **Languages:** Python · C/C++ · Rust · Java · Go · TypeScript · C#/.NET

## Elsewhere

- LinkedIn: [Samuele Pittore](https://www.linkedin.com/in/samuelepittore)
- Hugging Face: [samupitto](https://huggingface.co/samupitto)
- GitHub: [@samupitto](https://github.com/samupitto)
- X: [@samupitto](https://x.com/samupitto)
- Sponsor: [github.com/sponsors/samupitto](https://github.com/sponsors/samupitto)

---

*Measured, not hyped: if a number is on this page, there is a script that reproduces it.*
