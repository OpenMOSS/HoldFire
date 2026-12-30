<div align="center">

# HoldFire

**HoldFire: Beyond Per-Frame Reweighting for Proactive Streaming Video Dialogue**

<p>
  <a href="https://arxiv.org/abs/2612.44318"><img src="https://img.shields.io/badge/arXiv-2612.44318-b31b1b?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv 2612.44318"></a>
  <a href="https://github.com/OpenMOSS/MOSS-VL"><img src="https://img.shields.io/badge/OpenMOSS-MOSS--VL-2f6feb?style=flat-square&logo=github&logoColor=white" alt="OpenMOSS MOSS-VL"></a>
  <a href="https://github.com/OpenMOSS/StreamClock"><img src="https://img.shields.io/badge/OpenMOSS-StreamClock-181717?style=flat-square&logo=github&logoColor=white" alt="OpenMOSS StreamClock"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-2da44e?style=flat-square" alt="License Apache-2.0"></a>
</p>

<p>
  <a href="#overview">Overview</a> &nbsp;·&nbsp;
  <a href="#method">Method</a> &nbsp;·&nbsp;
  <a href="#main-results">Main Results</a> &nbsp;·&nbsp;
  <a href="#release-roadmap">Release Roadmap</a> &nbsp;·&nbsp;
  <a href="#openmoss-ecosystem--related-projects">OpenMOSS Ecosystem</a> &nbsp;·&nbsp;
  <a href="#citation">Citation</a>
</p>

<img src="assets/teaser.png" alt="HoldFire overview: single-event horizon collapse and closed-loop rollout comparison" width="100%"/>

</div>

> **Repository Status**: This repository currently hosts the paper overview, key figures, benchmark results, and BibTeX citation for **HoldFire** ([arXiv:2612.44318](https://arxiv.org/abs/2612.44318)). Training and evaluation code release is planned; feel free to star or watch this repository, or open an issue if you are interested in specific scripts or checkpoints.

---

## Overview

Proactive streaming video-language models must decide on every incoming frame whether to stay silent or speak, even though silent frames vastly outnumber event triggers. **HoldFire** investigates why existing frame-level imbalance remedies break down during closed-loop streaming rollout and introduces a simple, threshold-free interval objective that resolves false-alarm collapse and commentary repetition.

### Key Findings

- **Per-frame imbalance losses trade silence for false alarms and echo loops.** On a controlled 150K streaming corpus with `Qwen3-VL-4B` and `Qwen3-VL-8B`, published per-frame reweighting and subsampling losses recover sparse alerts only by firing on **46%–97%** of negative streams and duplicating **41%–77%** of live commentary.
- **Standard CE is horizon-miscalibrated, not contrast-deficient.** Analyzing multi-frame silent waits shows that unweighted cross-entropy (`Standard CE`) preserves strong trigger–silence separation with a deep silent cushion, whereas per-frame losses push silent margins onto the zero-threshold firing cliff. Adding a parameter-free wait-horizon logit bias to frozen `Standard CE` matches focal reweighting across seven streaming benchmarks without retraining and transfers to `Qwen2.5-VL-7B`.
- **Threshold-free streaming via HoldFire.** Because fixed inference offsets still require regime routing, ignore clip-by-clip wait length, and leave turn-taking loops unfixed, **HoldFire** refines Stage-1 `Standard CE` on a cluster-disjoint split using smooth-max silent-interval pooling, query-arrival and post-trigger silence guards, and reply-closing end-of-sequence supervision—running uniformly at native `b = 0` with no routing or cooldowns.

---

## Method

<p align="center">
  <img src="assets/method.png" alt="HoldFire structure-based token routing and objective" width="100%"/>
</p>

Without requiring task labels, **HoldFire** routes every training sequence in a single forward pass into four unit-weight terms:

1. **Standard Language-Modeling CE + Separate Reply-Closing EOS CE** to preserve response fluency and prevent long commentary utterances from diluting utterance-end supervision.
2. **Smooth-Max Silent-Interval Ceiling (`L_ceil`)** over visual wait windows and post-trigger tails, automatically deepening silent margins on longer waits while pushing triggers and silent peaks apart.
3. **Two-Boundary Causal Silence Guard (`L_guard`)** explicitly suppressing premature replies upon proactive query arrival and immediately after spoken triggers (`k <= 2`) to curb self-reinforcing echo loops.

---

## Main Results

### Seven-Benchmark Comparison on `Qwen3-VL-4B` & `Qwen3-VL-8B` (150K Pool, Native `b = 0`)

All trained models run uniformly at native zero threshold (`b = 0`) without regime routing or cooldowns; `Standard CE + Horizon Bias` evaluates the frozen `Standard CE` checkpoint with zero retraining using regime-routed analytical offsets.

| Scale | Method | IB FP ↓ | LS Win ↑ | LS Dup ↓ | RIVER All-4 ↑ | RIVER O.FP ↓ | 6-Bench excl. LS ↑ | 7-Bench Avg ↑ |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| **4B** | Standard CE | *2.9*<sup>s</sup> | 47.5 | 15.0 | 4.6 | 39.4 | 34.5 | 36.3 |
| **4B** | Streamo Focal | 46.4 | 38.2 | 67.6 | 53.2 | 9.4 | 52.9 | 50.8 |
| **4B** | AURA-Scaled | 87.0 | 55.2 | 44.3 | 29.5 | 39.8 | 44.5 | 46.0 |
| **4B** | OneStreamer PSTL | 97.1 | 49.5 | 40.6 | 3.9 | 10.4 | 40.0 | 41.4 |
| **4B** | Horizon-Weighted CE | **23.2** | 61.8 | 33.0 | 23.2 | 27.8 | 46.6 | 48.7 |
| **4B** | Standard CE + Horizon Bias<sup>§</sup> | 31.9 | 57.5 | 45.8 | 31.3 | 39.4 | 49.8 | 50.9 |
| **4B** | **HoldFire (Ours)** | 33.3 | **69.5** | **1.4** | **58.1** | **1.6** | **55.6** | **57.6** |
| **8B** | Standard CE | *8.7*<sup>s</sup> | 19.2 | 80.6 | 7.7 | 13.3 | 34.6 | 32.4 |
| **8B** | Streamo Focal | 60.9 | 34.2 | 60.2 | **60.5**<sup>n.s.</sup> | 3.1 | 54.9 | 52.0 |
| **8B** | AURA-Scaled | 88.4 | 30.2 | 73.0 | 12.1 | 70.0 | 44.6 | 42.5 |
| **8B** | OneStreamer PSTL | 89.9 | 21.5 | 76.8 | 1.6 | 73.9 | 42.5 | 39.5 |
| **8B** | Horizon-Weighted CE | **23.2** | 31.5 | 74.4 | 12.2 | 49.5 | 47.5 | 45.2 |
| **8B** | Standard CE + Horizon Bias<sup>§</sup> | 36.2 | 40.8 | 73.0 | 47.8 | 13.5 | 53.7 | 51.9 |
| **8B** | **HoldFire (Ours)** | 30.4 | **79.8** | **1.5** | 58.3 | **2.0** | **56.2** | **59.5** |

<sub><sup>s</sup>Alert-silent operating point (`RIVER All-4 < 8`), excluded from active-method FP bolding. <sup>§</sup>Zero-retrain analytical bias applied to frozen `Standard CE` with regime routing. <sup>n.s.</sup>8B RIVER All-4 difference vs. HoldFire is not statistically significant (`p = 0.125`); 8B 6-Bench excl. LS edge over Streamo (`+1.2` unrounded) is likewise non-significant (`p = 0.209`), while HoldFire significantly outperforms all six 4B baselines and five of six 8B baselines. `LS Win` / `LS Dup` here report the 200-event LiveSports-3K-CC subset evaluated across all 26 runs.</sub>

### Full LiveSports-3K-CC Commentary Evaluation (`N = 1,702` All Events)

| Scale | Method | Win Rate vs. GPT-4o ↑ | Cov. (%) | Emits/min | Words/Event | Exact Dup ↓ | 3g-Rep ↓ |
|---|---|---:|---:|---:|---:|---:|---:|
| **4B** | Standard CE (`b = 0`) | 51.4 | 72.9 | 2.4 | 26.6 | 14.7 | 15.5 |
| **4B** | Standard CE + Horizon Bias | 60.6 | 99.5 | 20.2 | 171.0 | 37.6 | 42.9 |
| **4B** | Standard CE + Horizon Bias + 2s Cooldown | 67.5 | 99.0 | 11.9 | 93.1 | 23.4 | 27.0 |
| **4B** | **HoldFire (Ours, `b = 0`)** | **70.6** | 95.1 | 3.6 | 21.8 | **1.0** | **1.4** |
| **8B** | Standard CE (`b = 0`) | 14.9 | 29.8 | 11.3 | 262.6 | 64.0 | 79.3 |
| **8B** | Standard CE + Horizon Bias | 39.9 | 99.1 | 63.5 | 1349.9 | 68.0 | 83.3 |
| **8B** | Standard CE + Horizon Bias + 2s Cooldown | 51.4 | 99.0 | 17.3 | 296.6 | 37.4 | 54.2 |
| **8B** | **HoldFire (Ours, `b = 0`)** | **79.3** | 100.0 | 4.8 | 29.1 | **4.2** | **4.9** |

---

## Release Roadmap

- [x] Paper released on arXiv ([arXiv:2612.44318](https://arxiv.org/abs/2612.44318))
- [ ] Training & evaluation code release (planned)

---

## OpenMOSS Ecosystem & Related Projects

- **[OpenMOSS/MOSS-VL](https://github.com/OpenMOSS/MOSS-VL)** ([arXiv:2608.15045](https://arxiv.org/abs/2608.15045) · [HF Weights](https://huggingface.co/OpenMOSS-Team/MOSS-VL-Realtime)): Open-weight cross-attention vision-language model series for long-form and real-time streaming video understanding.
- **[OpenMOSS/StreamClock](https://github.com/OpenMOSS/StreamClock)** ([arXiv:2612.44261](https://arxiv.org/abs/2612.44261) · [HF Dataset](https://huggingface.co/datasets/OpenMOSS-Team/StreamClock)): Bilingual streaming benchmark and diagnostic suite for temporal commitments and real-time scheduling.

---

## Citation

If you find **HoldFire** useful in your research, please cite our paper (see [`CITATION.bib`](CITATION.bib)):

```bibtex
@misc{tan2026holdfire,
  title         = {HoldFire: Beyond Per-Frame Reweighting for Proactive Streaming Video Dialogue},
  author        = {Tan, Chenkun and Wang, Pengyu and Zhou, Shaojun and Huang, Zhan and Jiang, Botian and Qiu, Xipeng},
  year          = {2026},
  eprint        = {2612.44318},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2612.44318}
}
```
