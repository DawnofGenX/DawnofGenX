# Priyansh Kansara (`DawnofGenX`)

**AI Evaluation, Inference Reliability & Physical-AI Precision Engineering** — paired statistical CI gating, agent fault injection, C++20 ONNX Runtime backends, quantized-VLA benchmarks, and upstream OSS fixes.

| | |
|---|---|
| **Focus** | AI Evaluation & Inference Reliability · C++20 / ONNX Runtime · Physical AI & Robotics Precision |
| **Education** | 2nd-year B.Tech ENTC, KJ Somaiya College of Engineering · CGPA 9.15/10 · **class of 2029** |
| **Availability** | **Part-time remote now** · **Summer 2027 internships** |
| **Based in** | Mumbai, India (IST) · remote or hybrid |
| **Contact** | [pkansara0412@gmail.com](mailto:pkansara0412@gmail.com) · [LinkedIn](https://www.linkedin.com/in/priyansh-kansara-a35826368/) · [Resume (PDF)](assets/priyansh-kansara-resume.pdf) |

---

## Precision & Reliability Eval Suite

Four focused repositories connected by one shared paired-artifact contract — every producer emits deterministic SHA-256-hashed JSONL logs gated directly by **`quant-regress` `v2.1.0`** (`0/1/2` CI exit codes, vectorized paired bootstrap CIs, exact two-sided McNemar tests):

```mermaid
flowchart LR
    A["lm-eval / BFCL v3-v4\n(LLM & tool-call trajectories)"] --> G["quant-regress v2.1.0\nZero-GPU paired CI gate\n(bootstrap CI + McNemar)"]
    B["mcp-chaos v0.1.0\nstdio/HTTP JSON-RPC faults\n(drop_after_exec, poison, 429)"] --> G
    C["quant-regress-ort\nC++20 ONNX Runtime v1.32.0\n(CPU & CUDA EPs)"] --> G
    D["libero-vla-quant-suite\nDocker/OSMesa LIBERO\n(7-DoF SmolVLA precision)"] --> G
    G --> H["CI Verdict\n0 PASS / 1 FAIL / 2 ERROR\nJUnit XML + Step Summary"]
```

| Repository | Stack | Verified Empirical Proof |
|---|---|---|
| **[`quant-regress`](https://github.com/DawnofGenX/quant-regress)** [![PyPI](https://img.shields.io/pypi/v/quant-regress)](https://pypi.org/project/quant-regress/) [![CI](https://github.com/DawnofGenX/quant-regress/actions/workflows/ci.yml/badge.svg)](https://github.com/DawnofGenX/quant-regress/actions/workflows/ci.yml) | Python, NumPy, GitHub Action, BFCL v3/v4 | **4-point Weight × KV study** (`Qwen3-4B-Instruct-2507-FC`, vLLM 0.11.0, RTX 5090 Laptop 24 GB): `FP8W+FP8KV` (`8/0`, `p=0.0078`) and `W4A16+FP8KV` (`7/0`, `p=0.0156`) caused **one-way abstention collapse** (`15/0`) on `irrelevance` (`n=240`) with `0.00%` syntax breaks; flat accuracy masked `21/200` and `38/200` `state_cascade` flips. [Report →](https://github.com/DawnofGenX/quant-regress/blob/main/docs/benchmarks/bfcl-v4-qwen3-4b/README.md) |
| **[`mcp-chaos`](https://github.com/DawnofGenX/mcp-chaos)** [![PyPI](https://img.shields.io/pypi/v/mcp-chaos)](https://pypi.org/project/mcp-chaos/) [![CI](https://github.com/DawnofGenX/mcp-chaos/actions/workflows/ci.yml/badge.svg)](https://github.com/DawnofGenX/mcp-chaos/actions/workflows/ci.yml) | Pure-stdlib Python, JSON-RPC 2.0, Inspect AI plugin | **2-model n=100 chaos eval** (FP16, vLLM, Colab Tesla T4, 100 paired cases each): Qwen3-4B-Instruct-2507 dropped **98.0% → 49.0%** (−49.0 pts, p=3.18×10⁻¹³, 24/25 injection leaks incl. 4 unauthorized transfers, 7 double-writes); Qwen2.5-3B-Instruct dropped **77.0% → 33.0%** (−44.0 pts, p=1.14×10⁻¹³, 0/25 truncated-read survival). [Report →](https://github.com/DawnofGenX/mcp-chaos/blob/main/docs/benchmarks/multi-model-n100/README.md) |
| **[`quant-regress-ort`](https://github.com/DawnofGenX/quant-regress-ort)** | C++20, CMake, ONNX Runtime `v1.32.0`, CUDA EP | **CPU vs. CUDA EP benchmark** (RTX 5090 Laptop 24 GB, `n=100`): QDQ INT8 ResNet-18 hit **`2.67×` CPU speedup** (`8.68 → 3.25 ms`, top-1 `99%`, KL `0.0283`) while CUDA EP fell back via `Memcpy` nodes (`1.40 → 1.85 ms`); 7-DoF policy metrics emit zero-flag `quant-regress` JSONL. |
| **[`libero-vla-quant-suite`](https://github.com/DawnofGenX/libero-vla-quant-suite)** [![CI](https://github.com/DawnofGenX/libero-vla-quant-suite/actions/workflows/ci.yml/badge.svg)](https://github.com/DawnofGenX/libero-vla-quant-suite/actions/workflows/ci.yml) | Docker, EGL/OSMesa, LIBERO, `SmolVLA`, bitsandbytes | **Closed-loop + open-loop 7-DoF VLA ladder** (10 `libero_spatial` tasks): closed-loop `task_success` (Colab Tesla T4, `n=20` paired episodes, `n_action_steps=5`) fell **`85.0%` (FP16) → `80.0%` (INT8, +34% latency) → `55.0%` (NF4, −30.0 pts, `p=0.0703`, `1.53×` slower, flat `2,153 MB` VRAM)**; open-loop `action_within_eps` (`ε=0.05`, `n=50`, RTX 5090 Laptop 24 GB) fell `100% → 48% → 2%` (CPU INT8: `6.0%`, `8.0%` gripper flips). [Report →](https://github.com/DawnofGenX/libero-vla-quant-suite/blob/main/docs/report.md) |

### Additional Shipped Projects

| Project | Summary |
|---|---|
| **[`CiteSure`](https://github.com/DawnofGenX/citesure)** ([PyPI `0.2.3`](https://pypi.org/project/citesure/) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.DawnofGenX/citesure) · [Glama](https://glama.ai/mcp/servers/DawnofGenX/citesure)) | 3-tier local LLM citation verifier (link/status → extraction → opt-in NLI cross-encoder) with first-class `"can't verify"` abstention; profiled `121 claim-pairs/s` FP32 on RTX 5090 Laptop 24 GB and caught a `19.4`-pt dynamic INT8 collapse (`93/108 → 72/108`). |
| **[`Vishwas`](https://github.com/DawnofGenX/vishwas)** | Zero-cloud, deterministic WhatsApp verification pipeline (URL, APK, OCR, deepfake checks in 7 languages). Rejected an integration-passing detector at `0.54` AUC vs. a pre-committed `≥0.85` held-out bar. |
| **[`UARTScope`](https://github.com/DawnofGenX/uartscope)** (`v2.3.0`) | Open-source Python/FastAPI embedded telemetry analyzer with 6 bidirectional decoders (UART/I²C/SPI/CAN from DBC/Modbus), MQTT bridge, session replay/diffing, and RF Sentinel wire-v2 decoding. |

---

## Selected Open Source Contributions

- **Maintainer-merged behavior & feature fixes:** `bokeh` ×4, `filelock` ×3, `kpex` ×2, `agentes-chat` ×2, `atuin`, `dprint`, `fd`, `more-itertools`, `pyparsing`, `pipx`, `pytest-cov`, `importlib_metadata`, `pydantic-settings`.
- **Selected open evaluation, inference & robotics PRs:**
  - [`ShishirPatil/gorilla#1425`](https://github.com/ShishirPatil/gorilla/pull/1425) — guard `bfcl-eval`'s `QwenFCHandler` against malformed `<tool_call>` JSON missing `"arguments"` (4 live reproductions + regression test).
  - [`microsoft/onnxruntime#34683`](https://github.com/microsoft/onnxruntime/pull/34683) — fix plugin-EP `MetaDef` ID collisions on `virtual_model.onnx`.
  - [`google-deepmind/mujoco#4187`](https://github.com/google-deepmind/mujoco/pull/4187) — avoid fusing static child bodies with geoms into excluded parents.
  - [`LMCache/LMCache#7679`](https://github.com/LMCache/LMCache/pull/7679) · [`#7680`](https://github.com/LMCache/LMCache/pull/7680) · [`#7682`](https://github.com/LMCache/LMCache/pull/7682) · [`#7683`](https://github.com/LMCache/LMCache/pull/7683) · [`#7692`](https://github.com/LMCache/LMCache/pull/7692) — SHM lock release, p2p timeout cancellation, prefetch lease safety, and contiguous staging.
  - [`DLR-RM/stable-baselines3#2310`](https://github.com/DLR-RM/stable-baselines3/pull/2310) · [`#2311`](https://github.com/DLR-RM/stable-baselines3/pull/2311) · [`#2314`](https://github.com/DLR-RM/stable-baselines3/pull/2314) · [`Farama-Foundation/Gymnasium#1945`](https://github.com/Farama-Foundation/Gymnasium/pull/1945) · [`PX4/PX4-Autopilot#30500`](https://github.com/PX4/PX4-Autopilot/pull/30500)–[`#30502`](https://github.com/PX4/PX4-Autopilot/pull/30502).

---

## Writing

- [Measurement-first engineering: what hardware, safety, and a 0.5B model taught me about "does it work?"](https://dev.to/dawnofgenx/measurement-first-engineering-what-hardware-safety-and-a-05b-model-taught-me-about-does-it-4g7f)
- [Perplexity looked fine. Accuracy was 3.3%.](https://dev.to/dawnofgenx/perplexity-looked-fine-accuracy-was-33-hn2)
- [I rejected a model that passed everyone else's benchmark](https://dev.to/dawnofgenx/i-rejected-a-model-that-passed-everyone-elses-benchmark-33gm)

## Stack

- **Languages & Systems:** Python, C++20, C, CMake, FastAPI, Docker, GitHub Actions CI, Linux
- **AI Eval & Inference:** `vLLM`, ONNX Runtime (`v1.32.0`, CPU/CUDA EPs), `bfcl-eval`, `lm-eval`, Inspect AI, paired bootstrap & McNemar testing, FP8/INT4/NF4 quantization analysis, PyTorch, Hugging Face Transformers, MCP
- **Physical AI & Embedded:** LIBERO, MuJoCo, `SmolVLA`, UART, I²C, SPI, CAN (DBC), Modbus, MQTT, ESP32, Raspberry Pi, Altium Designer

## Consistency & Contact

Daily dated arXiv `cs.LG` notes in [`DawnofGenX/devlog`](https://github.com/DawnofGenX/devlog).

- **Resume:** [One-page PDF](assets/priyansh-kansara-resume.pdf)
- **Email:** [pkansara0412@gmail.com](mailto:pkansara0412@gmail.com)
- **LinkedIn:** [linkedin.com/in/priyansh-kansara-a35826368](https://www.linkedin.com/in/priyansh-kansara-a35826368/)
- **Portfolio:** https://dawnofgenx.github.io
- **dev.to:** https://dev.to/dawnofgenx
