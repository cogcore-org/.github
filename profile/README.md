<div align="center">

<img src="https://raw.githubusercontent.com/cogcore-org/cognitive-core/main/docs/figures/cogcore_banner.png" width="100%" alt="Cognitive Core — Decoupled Reasoning Cores & Swappable Knowledge Cartridges" />

<br/>

<p align="center">
  <a href="https://cogcore-org.github.io"><img src="https://img.shields.io/badge/Website-cogcore--org.github.io-0F766E?style=flat-square&logo=googlechrome&logoColor=white" alt="Project Website" /></a>
  <a href="https://github.com/cogcore-org/cognitive-core/releases/tag/v2.0.0"><img src="https://img.shields.io/badge/Release-v2.0.0-0EA5E9?style=flat-square&logo=github" alt="Release v2.0.0" /></a>
  <a href="https://huggingface.co/cogcore"><img src="https://img.shields.io/badge/HuggingFace-9%20Models-F97316?style=flat-square&logo=huggingface&logoColor=white" alt="HuggingFace Models" /></a>
  <a href="https://github.com/cogcore-org/cognitive-core/blob/main/docs/Cognitive_Core_v2.0_Technical_Report.pdf"><img src="https://img.shields.io/badge/v2.0%20Report-20p%20PDF-DC2626?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="v2.0 Technical Report PDF" /></a>
  <a href="https://github.com/cogcore-org/cognitive-core/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-EAB308?style=flat-square" alt="Apache-2.0 License" /></a>
</p>

</div>

**Cognitive Core** is an open-research program building **fact-stripped, epistemically honest, and cartridge-swappable Apache-2.0 language models (`3.46B–8.95B`)**. Our mission is simple: **keep core reasoning sharp inside drop-in model weights, and move mutable facts into swappable external cartridges** — eliminating stale-prior overrides and false refusals without retraining.

---

### Open-Source Ecosystem

| Resource | What You'll Find |
| :--- | :--- |
| [**`cogcore-org/cognitive-core`**](https://github.com/cogcore-org/cognitive-core) | Training/eval code, `<1 ms` linear-probe runtime (`cogcore.runtime.probes`), Apache-2.0 `benchmarks/` bundle, pure-Python `.cartridge` CLI/proxy/MCP server, and CI-verified tests. |
| [**`cogcore-org.github.io`**](https://cogcore-org.github.io) | Interactive project showcase, policy-conflict visualizer, benchmarks, and roadmap timeline. |
| [**HuggingFace Model Zoo (`cogcore`)**](https://huggingface.co/cogcore) | `9` Apache-2.0 models across `v2.0` (modular `INT4` `.kvcart` core + `2.09 GiB` GGUF + `L32/L25` probes), `v1.2` (code-protected `7.9B` & `3.5B`), `v1.1` (clean-room), and `v1.0` (foundational cores + dense `Truth` controls). |
| [**Technical Reports (`docs/`)**](https://github.com/cogcore-org/cognitive-core/tree/main/docs) | NeurIPS-style PDF reports for [`v2.0` (20 pages)](https://github.com/cogcore-org/cognitive-core/blob/main/docs/Cognitive_Core_v2.0_Technical_Report.pdf), [`v1.2` (18 pages)](https://github.com/cogcore-org/cognitive-core/blob/main/docs/Cognitive_Core_v1.2_Technical_Report.pdf), [`v1.1` (21 pages)](https://github.com/cogcore-org/cognitive-core/blob/main/docs/Cognitive_Core_v1.1_Technical_Report.pdf), and [`v1.0` (10 pages)](https://github.com/cogcore-org/cognitive-core/blob/main/docs/Cognitive_Core_v1.0_Technical_Report.pdf). |

---

### Research & Release Roadmap

<p align="center">
  <img src="https://raw.githubusercontent.com/cogcore-org/cognitive-core/main/docs/figures/cogcore_roadmap.png" width="100%" alt="Cognitive Core Research and Release Roadmap" />
</p>

> See [**`ROADMAP.md`**](https://github.com/cogcore-org/cognitive-core/blob/main/ROADMAP.md) for milestone details, verification criteria, and open research questions.

---

### Quickstart

```bash
# Run the 2.09 GiB v2.0 laptop core locally via Ollama
ollama run hf.co/cogcore/CogCore-2.0-3.5B-Qwen3:Q4_K_M

# Pack & query a 3.88x compressed INT4 .kvcart shard with conflict verification
pip install "cogcore[kv] @ git+https://github.com/cogcore-org/cognitive-core.git"
cogcore kv-pack ./policies/handbook.md -o handbook.kvcart --pack-mode prefill_int4 --model cogcore/CogCore-2.0-3.5B-Qwen3

# Serve the 7.9B reasoning core with vLLM
vllm serve cogcore/CogCore-1.2-7.9B-Qwen3.5 --dtype bfloat16 --max-model-len 8192
```
