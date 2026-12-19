<div align="center">

<img src="assets/logo.png" alt="MedWonder" width="320" />

<h1>MedWonder: Clinical World Modeling Via Medical Image Editing</h1>

<p>
  <strong>Visualizing clinically compatible follow-up state transitions conditioned on a baseline medical scan and documented clinical context.</strong>
</p>

<p>
  <a href="https://arxiv.org/abs/XXXX.XXXXX"><img src="https://img.shields.io/badge/Paper-arXiv_XXXX.XXXXX-B31B1B?style=flat-square&logo=arxiv&logoColor=white" alt="Paper" /></a>
  <a href="https://yihdu.github.io/MedWonder"><img src="https://img.shields.io/badge/Project-Page-173D70?style=flat-square&logo=githubpages&logoColor=white" alt="Project Page" /></a>
  <a href="https://huggingface.co/YihDu/MedWonder"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Model-MedWonder-FFD21E?style=flat-square" alt="HF Model" /></a>
  <a href="https://huggingface.co/YihDu/MedWonder-Verifier"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Verifier-MedWonder--Verifier-F59E0B?style=flat-square" alt="HF Verifier" /></a>
  <a href="https://huggingface.co/datasets/YihDu/MedWonder-220K"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Corpus-MedWonder--220K-7763A8?style=flat-square" alt="HF Corpus" /></a>
  <a href="https://huggingface.co/datasets/YihDu/MedWonder-Bench"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Benchmark-MedWonder--Bench-315589?style=flat-square" alt="HF Benchmark" /></a>
</p>

<p>
  <a href="#overview">Overview</a> ·
  <a href="#release-hub">Release Hub</a> ·
  <a href="#method">Method</a> ·
  <a href="#medwonder-bench">Benchmark</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#ethical-use--limitations">Ethical Use</a> ·
  <a href="#citation">Citation</a>
</p>

</div>

<!-- Uncomment after exporting release figures into assets/ -->
<!--
<p align="center">
  <img src="assets/fig1_overview.png" alt="MedWonder Overview" width="96%" />
</p>
-->

---

## News & Release Status

- **[Release Prep]** Official repository structure, model cards, and dataset cards are staged. Artifacts will be populated and unlocked upon public release:
  - [ ] Paper & Project Page (`https://arxiv.org/abs/XXXX.XXXXX`)
  - [ ] Inference & Evaluation Code
  - [ ] Model Weights (`MedWonder` SFT & RL checkpoints)
  - [ ] Anti-Shortcut Reward Model (`MedWonder-Verifier`)
  - [ ] Training Corpus (`MedWonder-220K`, Tier A direct Parquet + Tier B manifests)
  - [ ] Overlap-Audited Benchmark & Checkpoint Exposure Ledger (`MedWonder-Bench`)
  - [ ] Training Scripts (Progressive SFT & Noise-Aware Decoupled RL)

---

## Overview

Given a baseline medical scan and a documented intervention, can an image editor visualize a plausible follow-up **without being told which finding changed**?

**MedWonder** formulates medical image editing as **visual clinical world modeling** $p_\theta(s_{t+1} \mid s_t, a)$, moving beyond prescribed appearance editing to model clinically compatible state transitions across modalities and multi-step longitudinal trajectories.

- **MedWonder-220K Corpus**: Combines **Controlled Edits** (restoration/enhancement, localized add/remove, cross-modal and cardiac phase transformations) with literature-grounded **Clinical Transition Edits** paired with matched **explicit** (visual change stated) and **implicit** (clinical circumstances only) instructions, plus disjoint cross-hospital longitudinal supplements (NIH ChestX-ray14 and OASIS-2).
- **Progressive Medical SFT + Noise-Aware Decoupled RL**: Standardizes all training and inference to unified aspect-preserving $512^2$-area geometry ($W, H$ divisible by 32, $\max(W,H) \le 2048$), followed by online reinforcement learning with an **anti-shortcut dual-channel clinical reward model** (`MedWonder-Verifier`) that decouples state transition ($r_{\mathrm{trans}}$) from anatomical fidelity ($r_{\mathrm{fid}}$) across noise scales $\sigma(t)$.
- **MedWonder-Bench & Exposure Ledger**: An overlap-audited three-tier evaluation ladder (L0 Controlled Manipulation, L1 Matched Explicit/Implicit Transitions including Core-300, L2 Multi-Step Longitudinal Rollouts on LUMIERE) paired with external validation (GRAPE, MIMIC-EDIT) and a public `pair_id`/`group_id`/SHA-256 **Exposure Ledger**.

---

## Release Hub

| Artifact | Resource | Description | Status |
| :--- | :--- | :--- | :--- |
| **Editor Model** | [🤗 `YihDu/MedWonder`](https://huggingface.co/YihDu/MedWonder) | MedWonder (Qwen-Image-2.1 backbone; Progressive SFT + RL checkpoints) | Pending Release |
| **Reward / Verifier** | [🤗 `YihDu/MedWonder-Verifier`](https://huggingface.co/YihDu/MedWonder-Verifier) | Anti-shortcut dual-channel clinical verifier (Qwen3.5-27B backbone) | Pending Release |
| **Training Corpus** | [🤗 `YihDu/MedWonder-220K`](https://huggingface.co/datasets/YihDu/MedWonder-220K) | MedWonder-220K (Controlled, Clinical Explicit/Implicit, Longitudinal, RL pool) | Pending Release |
| **Benchmark & Ledger** | [🤗 `YihDu/MedWonder-Bench`](https://huggingface.co/datasets/YihDu/MedWonder-Bench) | MedWonder-Bench (L0 / L1 / Core-300 / L2 / External manifests + Exposure Ledger) | Pending Release |
| **Code & Scripts** | [`YihDu/MedWonder`](https://github.com/YihDu/MedWonder) | Inference, training, evaluation, and dataset reconstruction code | Pending Release |

---

## Method

<!--
<p align="center">
  <img src="assets/fig2_corpus_construction.png" alt="MedWonder Corpus and Training Pipeline" width="96%" />
</p>
-->

1. **Unified Aspect-Preserving Geometry**: All condition and target images share identical 32-aligned dimensions at $512^2$ effective area ($\max(W,H) \le 2048$), preventing aspect distortion and resolution shortcuts between controlled and literature tracks.
2. **Progressive Medical SFT**: Builds localized manipulation, anatomical preservation, and clinical transition semantics smoothly over `Qwen-Image-2.1`.
3. **Dual-Channel Anti-Shortcut Reward Modeling (`MedWonder-Verifier`)**: Scores four axes—task adherence ($q_{\mathrm{task}}$), content preservation ($q_{\mathrm{pres}}$), clinical plausibility ($q_{\mathrm{clin}}$), and technical quality ($q_{\mathrm{qual}}$)—via `PASS`–`FAIL` logit margins, combined with hinge caps and near-no-op gating into separate transition ($r_{\mathrm{trans}}$) and fidelity ($r_{\mathrm{fid}}$) channels.
4. **Noise-Aware Decoupled Policy Optimization**: Applies a noise-dependent schedule $w_{\mathrm{trans}}(\sigma(t))$ so high-noise steps prioritize macroscopic pathology transition while low-noise steps refine fine anatomical boundaries and texture.

---

## MedWonder-Bench

| Tier | Scope | Scale | Key Evaluation Focus |
| :--- | :--- | :--- | :--- |
| **Part I (L0)** | Controlled Manipulation | **1,508** tasks (228 restoration, 1,280 localized across 31 task types) | ROI PSNR / MAE & Change-IoU vs. outside-ROI Pres. MAE + `Copy-Source` bound |
| **Part II (L1)** | Matched Clinical Transitions | **1,941** held-out pairs / **1,576** matched dual-instruction pairs / **Core-300** (>11 modalities) | Matched Explicit vs. Implicit guidance + mismatched negative controls |
| **Part III (L2)** | Multi-Step Longitudinal Rollout | **LUMIERE**: **86** patients, **501** transitions, **65** complete 3-step chains | Teacher-Forcing vs. Autoregressive Rollout ($s_0 \to \hat{s}_1 \to \hat{s}_2 \to \hat{s}_3$) vs. Direct Skip |
| **External** | Non-VLM & Out-of-Cohort Checks | **GRAPE** (106 subjects, 105 chains) · **MIMIC-EDIT** (334 CXRs, frozen DenseNet121 probe) | Cross-hospital longitudinal validity & objective diagnostic readout |

### Main Results Summary *(To be populated upon final checkpoint freeze)*

| Method | Part I Rest. PSNR $\uparrow$ | Part I Loc. ROI PSNR $\uparrow$ | Part I Pres. MAE $\downarrow$ | Part I Change IoU $\uparrow$ | Part II Expl. Adh. $\uparrow$ | Part II Impl. Comp. $\uparrow$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Qwen-Image-2.1 | 27.476 | 17.077 | 0.042 | 0.258 | TBD | TBD |
| OmniGen2-MIE | 26.179 | 16.119 | 0.015 | 0.134 | TBD | TBD |
| **MedWonder-SFT** | TBD | TBD | TBD | TBD | TBD | TBD |
| **MedWonder (Ours)** | **TBD** | **TBD** | **TBD** | **TBD** | **TBD** | **TBD** |

---

## Quick Start

> **Note:** Executable inference, training, and benchmark code will be released in this repository upon publication.

```bash
# 1. Clone the repository (once public)
git clone https://github.com/YihDu/MedWonder.git
cd MedWonder

# 2. Environment setup (TBD)
# pip install -r requirements.txt

# 3. Run single-image medical editing / clinical follow-up rollout (TBD)
# python infer.py \
#   --model YihDu/MedWonder \
#   --image examples/baseline_cxr.png \
#   --instruction "Show the follow-up radiograph after right chest tube placement." \
#   --output outputs/followup.png

# 4. Evaluate on MedWonder-Bench (TBD)
# python eval/run_medwonder_bench.py \
#   --model YihDu/MedWonder \
#   --bench YihDu/MedWonder-Bench \
#   --subset part2_clinical_L1_core300
```

---

## Ethical Use & Limitations

- **Research Use Only — Not for Clinical Decision-Making**: MedWonder is intended strictly for research on instruction-guided medical image editing, retrospective scenario visualization, educational illustration, and model failure analysis. Generated images **must be clearly labeled as synthetic**, kept separate from patient medical records, and **must never be used** for autonomous diagnosis, prognosis, or treatment selection.
- **Scope & Curation Limitations**: MedWonder models 2D observable, evidence-supported visual changes over single-step and bounded multi-step horizons; it does not perform 3D volumetric reconstruction, physiological modeling, or individual causal treatment-effect estimation. Literature-derived clinical transitions are model-assisted and have not undergone independent clinician review.
- **Data Licensing & Attribution**: Source-restricted medical cohorts (e.g., MIMIC-EDIT, FastMRI, OASIS-2, AAPM LDCT) are distributed strictly as manifests and reconstruction metadata rather than raw redistributed images. Please review [`RESEARCH_USAGE_NOTICE.md`](RESEARCH_USAGE_NOTICE.md) and each dataset card before use.

---

## Acknowledgements

MedWonder builds on [Qwen-Image](https://github.com/QwenLM), [DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio), and [Flow-Factory](https://github.com/Flow-Factory). We gratefully acknowledge the creators of the open medical imaging datasets and evaluation benchmarks (including MedEBench, MieDB, MedGEN-Bench, ICG-CXR, MIMIC-EDIT, LUMIERE, GRAPE, NIH ChestX-ray14, and OASIS-2) that enabled this research.

---

## Citation

If you find MedWonder, MedWonder-220K, or MedWonder-Bench useful in your research, please cite:

```bibtex
@article{medwonder2026,
  title   = {MedWonder: Clinical World Modeling Via Medical Image Editing},
  author  = {Author List TBD},
  journal = {arXiv preprint arXiv:XXXX.XXXXX},
  year    = {2026}
}
```
