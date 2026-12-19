<div align="center">

<img src="assets/logo.png" alt="MedWonder Logo" width="240" />

<h1>MedWonder: Clinical World Modeling Via Medical Image Editing</h1>

<p>
  <strong>Visualizing clinically compatible follow-up state transitions conditioned on a baseline medical scan and documented clinical context.</strong>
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
  <a href="#medwonder-220k">MedWonder-220K</a> &nbsp;·&nbsp;
  <a href="#medwonder-bench">MedWonder-Bench</a> &nbsp;·&nbsp;
  <a href="#quick-start">Quick Start</a> &nbsp;·&nbsp;
  <a href="#ethical-use--limitations">Ethics</a> &nbsp;·&nbsp;
  <a href="#citation">Citation</a>
</p>

<br />

<img src="assets/fig1_overview.png" alt="MedWonder Overview: Problem Formulation, Edit Capacity, and Dataset Composition" width="98%" />

<p>
  <sub><b>Figure 1.</b> (a) Moving from explicit visual edits to implicit visual clinical world modeling. (b) Unified edit capacity across visual fidelity restoration, controlled localized medical editing, and real-world longitudinal clinical transitions. (c) Modality and anatomical composition of MedWonder-220K.</sub>
</p>

</div>

---

## Overview

Given a baseline medical scan and a documented intervention, can an image editor visualize a plausible follow-up **without being told which finding changed**?

**MedWonder** formulates medical image editing as **visual clinical world modeling** — learning conditional state transitions <code>p<sub>θ</sub>(s<sub>t+1</sub> | s<sub>t</sub>, a)</code> across modalities and multi-step longitudinal trajectories.

- **MedWonder-220K Corpus**: Pairs **Controlled Edits** (restoration, enhancement, localized add/remove, cross-modal and cardiac phase translation) with literature-grounded **Clinical Transition Edits** carrying matched **explicit** (visual change stated) and **implicit** (clinical circumstances only) instructions, plus disjoint cross-hospital longitudinal cohorts (NIH ChestX-ray14 and OASIS-2).
- **Progressive Medical SFT & Noise-Aware Decoupled RL**: Standardizes training and inference to unified aspect-preserving **512²-area geometry** (<code>W, H</code> divisible by 32, <code>max(W, H) ≤ 2048</code>), followed by online reinforcement learning with an **anti-shortcut dual-channel verifier** (`MedWonder-Verifier`) that decouples state transition (<code>r<sub>trans</sub></code>) from anatomical fidelity (<code>r<sub>fid</sub></code>) across flow-matching noise levels <code>σ(t)</code>.
- **MedWonder-Bench & Exposure Ledger**: An overlap-audited three-tier evaluation ladder (**L0** Controlled Manipulation, **L1** Matched Explicit/Implicit Transitions including Core-300, **L2** Multi-Step Longitudinal Rollouts on LUMIERE) paired with external validation (GRAPE, MIMIC-EDIT) and a public <code>pair_id</code> / <code>group_id</code> / <code>SHA-256</code> **Exposure Ledger**.

---

## Release Hub

| Artifact | Repository | Description | Release Checklist |
| :--- | :--- | :--- | :---: |
| **Editor Model** | [`YihDu/MedWonder`](https://huggingface.co/YihDu/MedWonder) | MedWonder (`Qwen-Image-2.1` backbone; Progressive SFT & RL checkpoints) | Scheduled |
| **Clinical Verifier** | [`YihDu/MedWonder-Verifier`](https://huggingface.co/YihDu/MedWonder-Verifier) | Anti-shortcut dual-channel reward model (`Qwen3.5-27B` backbone) | Scheduled |
| **Training Corpus** | [`YihDu/MedWonder-220K`](https://huggingface.co/datasets/YihDu/MedWonder-220K) | MedWonder-220K (Tier A direct Parquet + Tier B DUA manifests) | Scheduled |
| **Benchmark & Ledger** | [`YihDu/MedWonder-Bench`](https://huggingface.co/datasets/YihDu/MedWonder-Bench) | MedWonder-Bench (L0 / L1 / Core-300 / L2 / External + Exposure Ledger) | Scheduled |
| **Code & Evaluation** | [`YihDu/MedWonder`](https://github.com/YihDu/MedWonder) | Inference, SFT/RL training, benchmark evaluation, and manifest scripts | Scheduled |

---

## Method

<div align="center">
  <img src="assets/fig2_pipeline.png" alt="MedWonder-220K Construction and Quality Control Pipeline" width="98%" />
  <p><sub><b>Figure 2.</b> Construction of <b>MedWonder-220K</b> across Part I (Controlled Edits) and Part II (Literature-Grounded Clinical Transition Edits) under shared zero-leakage auditing and source-specific quality control.</sub></p>
</div>

1. **Unified Aspect-Preserving Geometry**: All condition and target canvases share identical 32-aligned dimensions at **512²** effective area (<code>max(W, H) ≤ 2048</code>), preventing aspect distortion and resolution shortcuts between controlled and literature tracks.
2. **Progressive Medical SFT**: Builds localized manipulation, anatomical preservation, and clinical transition semantics smoothly over `Qwen-Image-2.1`.
3. **Dual-Channel Anti-Shortcut Reward Modeling (`MedWonder-Verifier`)**: Scores candidate edits along four axes — task adherence (<code>q<sub>task</sub></code>), content preservation (<code>q<sub>pres</sub></code>), clinical plausibility (<code>q<sub>clin</sub></code>), and technical quality (<code>q<sub>qual</sub></code>) — via `PASS`–`FAIL` logit margins, routed with hinge caps (<code>q̃<sub>d</sub> = min(q<sub>d</sub>, 0)</code>) and near-no-op gating into separate transition (<code>r<sub>trans</sub></code>) and fidelity (<code>r<sub>fid</sub></code>) channels.
4. **Noise-Aware Decoupled Policy Optimization**: Applies a monotonic noise-level schedule <code>w<sub>trans</sub>(σ(t))</code> so high-noise steps prioritize macroscopic pathology transition while low-noise steps refine fine anatomical boundaries and texture.

---

## MedWonder-220K

<div align="center">
  <img src="assets/fig_dataset_coverage.png" alt="MedWonder-220K Anatomical and Modality Coverage" width="76%" />
  <p><sub><b>Figure 3.</b> (a) Hierarchical anatomical coverage across coarse regions and fine subdivisions. (b) Modality distributions across Controlled Edits and Clinical Transition Edits.</sub></p>
</div>

- **Controlled Edits (Part I)**: Restoration & enhancement (denoising, deblurring, super-resolution, contrast, artifact removal, low-dose CT, accelerated MRI), mask-conditioned localized add/remove, and paired cross-modal / cardiac ED-to-ES transformations.
- **Clinical Transition Edits (Part II)**: Verified biomedical publication follow-up pairs across >11 modalities with matched explicit and implicit instructions, audited against outcome leakage and visual overlay artifacts.
- **Cross-Hospital Longitudinal Supplements**: Strictly disjoint **NIH ChestX-ray14** (3,100 same-patient pairs / 984 patients, 300 stable controls) and **OASIS-2** (558 MNI-registered axial T1 MRI pairs / 150 subjects), with 0/5,586 SHA-256 overlap against all held-out benchmarks.

---

## MedWonder-Bench

| Tier | Evaluation Focus | Scale | Key Controls & Metrics |
| :--- | :--- | :--- | :--- |
| **Part I (L0)** | Controlled Manipulation | **1,508** tasks (228 restoration, 1,280 localized across 31 task types) | ROI PSNR/MAE, Change-IoU, outside-ROI Pres. MAE, `Copy-Source` bound |
| **Part II (L1)** | Matched Clinical Transitions | **1,941** held-out pairs · **1,576** matched dual pairs · **Core-300** (>11 modalities) | Matched Explicit vs. Implicit guidance, `Copy-Source`, `Real-Target`, mismatched negatives |
| **Part III (L2)** | Multi-Step Longitudinal Rollout | **LUMIERE** glioblastoma CE-T1 MRI: **86** patients, **501** transitions, **65** 3-step chains | Teacher-Forcing vs. Autoregressive Rollout (<code>s<sub>0</sub> → ŝ<sub>1</sub> → ŝ<sub>2</sub> → ŝ<sub>3</sub></code>) vs. Direct Skip |
| **External** | Non-VLM & Out-of-Cohort Checks | **GRAPE** (106 subjects, 105 chains) · **MIMIC-EDIT** (334 CXRs, frozen DenseNet121) | Out-of-cohort longitudinal progression & objective multi-pathology diagnostic readout |

### Reference Baselines on MedWonder-Bench (Part I)

| Method | Category | Restoration PSNR ↑ | Restoration SSIM ↑ | Localized ROI PSNR ↑ | Outside-ROI Pres. MAE ↓ | Localized Change IoU ↑ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Qwen-Image-2.1 | General-Purpose | 27.476 | 0.767 | 17.077 | 0.042 | 0.258 |
| FLUX.2-klein-4B | General-Purpose | 19.126 | 0.633 | 15.466 | 0.042 | 0.268 |
| Qwen-Image-Edit-2511 | General-Purpose | 18.171 | 0.457 | 14.895 | 0.106 | 0.252 |
| Step1X-Edit | General-Purpose | 17.132 | 0.460 | 14.646 | 0.068 | 0.277 |
| UniMedVL | Generalist Medical | 16.588 | 0.459 | 13.104 | 0.161 | 0.282 |
| Med-Banana | Generalist Medical | 15.754 | 0.421 | 15.079 | 0.229 | 0.202 |
| OmniGen2-MIE | Generalist Medical | 26.179 | 0.716 | 16.119 | 0.015 | 0.134 |

> Full MedWonder-SFT and MedWonder RL scores across Part I, Part II (Core-300), Part III (LUMIERE), and external benchmarks will be published alongside the final checkpoint release.

---

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/YihDu/MedWonder.git
cd MedWonder

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run medical image editing or implicit clinical follow-up generation
python infer.py \
  --model YihDu/MedWonder \
  --image examples/baseline_cxr.png \
  --instruction "Show the follow-up radiograph after right chest tube placement." \
  --output outputs/followup.png

# 4. Evaluate on MedWonder-Bench
python eval/run_medwonder_bench.py \
  --model YihDu/MedWonder \
  --bench YihDu/MedWonder-Bench \
  --subset part2_clinical_L1_core300
```

---

## Ethical Use & Limitations

- **Research Use Only — Not for Clinical Deployment**: MedWonder is intended strictly for research on instruction-guided medical image editing, retrospective scenario visualization, educational illustration, and model failure analysis. Generated images **must be labeled as synthetic**, kept separate from patient medical records, and **must never be used** for autonomous diagnosis, prognosis, or treatment selection.
- **Scope & Curation**: MedWonder models 2D observable, evidence-supported visual changes over single-step and bounded multi-step horizons; it does not perform 3D volumetric reconstruction, physiological modeling, or individual causal treatment-effect estimation. Literature-derived clinical transitions are model-assisted and have not undergone independent clinician review.
- **Data Licensing & Attribution**: Source-restricted cohorts governed by DUAs (e.g., MIMIC-EDIT, FastMRI, OASIS-2, AAPM LDCT) are distributed strictly as manifests and reconstruction metadata rather than raw redistributed images. See [`RESEARCH_USAGE_NOTICE.md`](RESEARCH_USAGE_NOTICE.md) and each Hugging Face dataset card for full terms.

---

## Acknowledgements

MedWonder builds on [Qwen-Image](https://github.com/QwenLM), [DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio), and [Flow-Factory](https://github.com/Flow-Factory). We gratefully acknowledge the creators of the open medical imaging cohorts and benchmarks — including MedEBench, MieDB, MedGEN-Bench, ICG-CXR, MIMIC-EDIT, LUMIERE, GRAPE, NIH ChestX-ray14, and OASIS-2 — that made this work possible.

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
