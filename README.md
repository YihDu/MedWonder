<div align="center">

<img src="assets/logo.png" alt="MedWonder Logo" width="220" />

<h1>MedWonder: Clinical World Modeling Via Medical Image Editing</h1>

<p>
  <strong>Visualizing clinically compatible follow-up state transitions conditioned on a baseline medical scan and clinical context.</strong>
</p>

<p>
  <a href="#citation"><img src="https://img.shields.io/badge/Paper-Preprint_Forthcoming-B31B1B?style=flat-square&logo=arxiv&logoColor=white" alt="Paper Preprint" /></a>
  <a href="https://huggingface.co/YihDu/MedWonder"><img src="https://img.shields.io/badge/HuggingFace-Model-173D70?style=flat-square&logo=huggingface&logoColor=FFD21E" alt="HF Model" /></a>
  <a href="https://huggingface.co/YihDu/MedWonder-Verifier"><img src="https://img.shields.io/badge/HuggingFace-Verifier-5B65B8?style=flat-square&logo=huggingface&logoColor=FFD21E" alt="HF Verifier" /></a>
  <a href="https://huggingface.co/datasets/YihDu/MedWonder-220K"><img src="https://img.shields.io/badge/HuggingFace-MedWonder--220K-7763A8?style=flat-square&logo=huggingface&logoColor=FFD21E" alt="HF Corpus" /></a>
  <a href="https://huggingface.co/datasets/YihDu/MedWonder-Bench"><img src="https://img.shields.io/badge/HuggingFace-MedWonder--Bench-D9777F?style=flat-square&logo=huggingface&logoColor=FFD21E" alt="HF Benchmark" /></a>
</p>

<p>
  <a href="#overview">Overview</a> &nbsp;·&nbsp;
  <a href="#release-hub">Release Hub</a> &nbsp;·&nbsp;
  <a href="#method">Method</a> &nbsp;·&nbsp;
  <a href="#results">Results</a> &nbsp;·&nbsp;
  <a href="#quick-start">Quick Start</a> &nbsp;·&nbsp;
  <a href="#ethical-use">Ethical Use</a> &nbsp;·&nbsp;
  <a href="#citation">Citation</a>
</p>

<br />

<img src="assets/banner.png" alt="MedWonder Visual Banner" width="100%" />

</div>

---

## Overview

**MedWonder** formulates medical image editing as **visual clinical world modeling**: given a baseline medical scan and documented clinical context, generating clinically compatible follow-up state transitions while preserving unaffected anatomy.

---

## Release Hub

| Artifact | Repository | Description |
| :--- | :--- | :--- |
| **Model** | [`YihDu/MedWonder`](https://huggingface.co/YihDu/MedWonder) | MedWonder medical image editing & clinical world model checkpoints |
| **Verifier** | [`YihDu/MedWonder-Verifier`](https://huggingface.co/YihDu/MedWonder-Verifier) | MedWonder clinical reward model / verifier |
| **Corpus** | [`YihDu/MedWonder-220K`](https://huggingface.co/datasets/YihDu/MedWonder-220K) | MedWonder-220K training corpus & license-tiered manifests |
| **Benchmark** | [`YihDu/MedWonder-Bench`](https://huggingface.co/datasets/YihDu/MedWonder-Bench) | MedWonder-Bench evaluation suite & exposure ledger |
| **Code** | [`YihDu/MedWonder`](https://github.com/YihDu/MedWonder) | Inference, training, and evaluation codebase |

---

## Method

*Method overview, architectural diagrams, and training details will be released alongside the paper.*

---

## Results

*Benchmark protocols, quantitative tables, and qualitative comparisons will be updated upon public release.*

---

## Quick Start

*Environment setup, inference scripts, and evaluation commands will be provided with the code release.*

---

## Ethical Use

- **Research Use Only**: MedWonder is intended strictly for academic research, benchmarking, educational illustration, and model failure analysis.
- **Not for Clinical Deployment**: Generated images are synthetic and must be labeled accordingly, kept separate from patient records, and never used for clinical diagnosis, prognosis, or treatment decisions.
- **Data Licensing**: Upstream medical cohorts governed by Data Use Agreements (DUAs) are distributed strictly as manifests rather than raw images. See [`RESEARCH_USAGE_NOTICE.md`](RESEARCH_USAGE_NOTICE.md) for full terms.

---

## Citation

```bibtex
@misc{medwonder2026,
  title        = {MedWonder: Clinical World Modeling Via Medical Image Editing},
  author       = {MedWonder Team},
  year         = {2026},
  howpublished = {\url{https://github.com/YihDu/MedWonder}}
}
```
