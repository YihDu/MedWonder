<div align="center">

<img src="assets/logo.png" alt="MedWonder Logo" width="200" />

<h1>MedWonder: Clinical World Modeling Via Medical Image Editing</h1>

<p>
  <strong>Visualizing clinically compatible follow-up state transitions conditioned on a baseline medical scan and clinical context.</strong>
</p>

<p>
  <img src="https://img.shields.io/badge/Status-Early_Preview-B8533E?style=flat-square" alt="Early Preview" />
  <a href="#citation"><img src="https://img.shields.io/badge/Paper-Preprint_Forthcoming-B31B1B?style=flat-square&logo=arxiv&logoColor=white" alt="Paper Preprint" /></a>
  <a href="#release-todo"><img src="https://img.shields.io/badge/Code_%26_Weights-Coming_Soon-173D70?style=flat-square" alt="Code and Weights Coming Soon" /></a>
  <a href="#release-todo"><img src="https://img.shields.io/badge/Corpus_%26_Bench-Coming_Soon-7763A8?style=flat-square" alt="Corpus and Benchmark Coming Soon" /></a>
  <a href="RESEARCH_USAGE_NOTICE.md"><img src="https://img.shields.io/badge/License-Research_Only-3F3F46?style=flat-square" alt="Research Only License" /></a>
</p>

<p>
  <a href="#overview">Overview</a> &nbsp;·&nbsp;
  <a href="#framework">Framework</a> &nbsp;·&nbsp;
  <a href="#medwonder-ecosystem">Ecosystem</a> &nbsp;·&nbsp;
  <a href="#release-todo">Release Todo</a> &nbsp;·&nbsp;
  <a href="#ethical-use">Ethical Use</a> &nbsp;·&nbsp;
  <a href="#citation">Citation</a>
</p>

<br />

<img src="assets/fig1_overview.png" alt="MedWonder Overview: Problem Formulation, Edit Capacity, and Dataset Composition" width="100%" />
<p>
  <sub>
    <strong>MedWonder Overview.</strong> Bridging spatially grounded <em>explicit edits</em> and context-driven <em>clinical world editing</em> across restoration, localized modification, and real-world longitudinal follow-up transitions.
  </sub>
</p>

</div>

> [!NOTE]
> **Early Project Preview:** This repository serves as the official public home for **MedWonder**. The paper preprint, evaluation suite, inference/training codebase, model checkpoints, and license-tiered data manifests will be released here in stages as tracked in the [Release Todo](#release-todo) below.

---

## Overview

Existing medical image editors execute prescribed visual edits, but struggle to infer plausible follow-up state transitions from clinical context alone—and standard single-target fine-tuning often couples target pathology with acquisition shifts or collapses into copy-through shortcuts.

**MedWonder** formulates medical image editing as **visual clinical world modeling**: given a baseline medical scan and documented clinical context, generating clinically compatible follow-up states while preserving unaffected anatomy.

<table>
  <tr>
    <td width="33.3%" valign="top">
      <h4>🩺 Clinical World Modeling</h4>
      Unifies <em>explicit editing</em> (prescribed visual changes) and <em>implicit clinical transitions</em> (context-only follow-up prediction) within one conditional flow-matching editor.
    </td>
    <td width="33.3%" valign="top">
      <h4>🛡️ Anti-Shortcut RL Alignment</h4>
      Pairs smooth progressive SFT with an anti-shortcut dual-channel clinical reward model and noise-aware decoupled policy optimization, separating macroscopic clinical change from fine anatomical preservation.
    </td>
    <td width="33.3%" valign="top">
      <h4>🧭 Verified &amp; Compliant Ecosystem</h4>
      Backed by <strong>MedWonder-220K</strong> and the item-verified, zero-leakage 4-track <strong>MedWonder-Bench</strong>, distributed under strict license tiering (open direct shards vs. DUA-compliant manifests).
    </td>
  </tr>
</table>

---

## Framework

### 1. Two-Track Data Construction &amp; Quality Control (`MedWonder-220K`)

<div align="center">
  <img src="assets/fig2_pipeline.png" alt="MedWonder Two-Track Corpus Construction and Quality Control Pipeline" width="100%" />
  <p>
    <sub>
      <strong>Corpus Construction Pipeline.</strong> Part I builds standardized controlled primitives (enhancement, mask-guided semantic editing, and cross-modal translation) from public datasets; Part II mines and verifies real-world clinical follow-up pairs from biomedical literature with matched explicit and implicit instructions under shared quality control and zero-leakage splitting.
    </sub>
  </p>
</div>

### 2. Progressive Learning &amp; Noise-Aware Decoupled Alignment

<table>
  <tr>
    <td width="33.3%" valign="top">
      <h4>1 · Smooth Progressive SFT</h4>
      Ramps smoothly across controlled primitives, explicit clinical edits, and implicit clinical transitions with balanced replay so spatial precision and outside-target preservation carry into real follow-up pairs.
    </td>
    <td width="33.3%" valign="top">
      <h4>2 · Dual-Channel Clinical Verifier</h4>
      Scores state transition and anatomical fidelity separately with no-op gating, hinge capping, and programmatic counterfactual negatives to block label, border, and copy-through shortcuts.
    </td>
    <td width="33.3%" valign="top">
      <h4>3 · Noise-Aware Decoupled RL</h4>
      Shifts credit from clinical state transition at high noise to fine anatomical preservation at low noise, enabling stable reference-free alignment on real longitudinal pairs.
    </td>
  </tr>
</table>

---

## MedWonder Ecosystem

All release artifacts will be published progressively with full documentation and license compliance:

| Component | Role | Release Status |
| :--- | :--- | :--- |
| **MedWonder** | Medical image editing &amp; clinical world model checkpoints (SFT + RL) | `Coming Soon` |
| **MedWonder-Verifier** | Anti-shortcut dual-channel clinical reward model / verifier | `Coming Soon` |
| **MedWonder-220K** | Two-track training corpus &amp; license-tiered manifests | `Coming Soon` |
| **MedWonder-Bench** | 4-track item-verified, zero-leakage benchmark &amp; exposure ledger | `Coming Soon` |
| **Codebase** | Inference, progressive SFT, decoupled RL, and benchmark evaluation | `Coming Soon` |

---

## Release Todo

- [x] **Early Project Preview** — Project overview, framework figures, and research usage notice
- [ ] **Paper Preprint &amp; Project Page** — Full paper, visual galleries, and quantitative tables
- [ ] **MedWonder-Bench** — 4-track evaluation suite (controlled primitives, multi-source clinical transitions, counterfactual what-if/restraint, longitudinal rollouts) and exposure ledger
- [ ] **Inference Code &amp; Pretrained Checkpoints** — Release weights and inference scripts for **MedWonder** and **MedWonder-Verifier**
- [ ] **Training &amp; RL Codebase** — Smooth progressive SFT, dual-channel reward modeling, and noise-aware decoupled RL
- [ ] **MedWonder-220K Corpus** — License-tiered release (Tier A open Parquet shards + Tier B DUA-compliant manifest builders)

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
