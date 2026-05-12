<h1 align="center">
  <b>Reasoning Emerges from Constrained Inference Manifolds in Large Language Models</b><br>
</h1>

<p align="center">
  <a href="https://arxiv.org/abs/2605.08142"><img src="https://img.shields.io/badge/arXiv-2605.08142-b31b1b.svg?logo=arxiv&style=for-the-badge"></a>
  <a href="https://pypi.org/project/perceptual-manifold-geometry/"><img src="https://img.shields.io/badge/PyPI-perceptual--manifold--geometry-3775A9?style=for-the-badge&logo=pypi&logoColor=white"></a>
</p>


---

## Overview

Reasoning in large language models is predominantly evaluated through labeled benchmarks, conflating task performance with the quality of internal inference. This work studies reasoning as an **intrinsic dynamical process** by examining the evolution of internal representations during inference.

<p align="center">
  <img src="static/images/figure1.webp" width="90%" /><br>
  <em>Figure 1: Inference-time reasoning dynamics self-organize into low-dimensional manifolds.</em>
</p>

<p align="center">
  <img src="static/images/figure2.webp" width="90%" /><br>
  <em>Figure 2: Low-dimensional organization is robust across stimuli and decoupled from global representational capacity.</em>
</p>

<p align="center">
  <img src="static/images/figure3.webp" width="90%" /><br>
  <em>Figure 3: Geometric compression alone does not explain robust reasoning.</em>
</p>

<p align="center">
  <img src="static/images/figure4.webp" width="90%" /><br>
  <em>Figure 4: An admissible regime of inference dynamics jointly constrains geometry, information and performance.</em>
</p>

<p align="center">
  <img src="static/images/figure5.webp" width="90%" /><br>
  <em>Figure 5: Expressive capacity stabilizes inference dynamics and enables a unified structural diagnostic.</em>
</p>

## Key Findings

* **Manifold Collapse** — Inference-time representations spontaneously collapse onto low-dimensional manifolds embedded within high-dimensional representation spaces
* **Compression Is Not Enough** — Models with similarly low intrinsic dimensionality can exhibit very different reasoning behavior; geometric compression alone cannot explain reasoning quality
* **Constrained Structural Regime** — Effective reasoning emerges when three conditions are jointly satisfied: adequate representational expressivity, spontaneous manifold compression, and preservation of non-degenerate information volume
* **Label-free Diagnostic** — A unified scalar diagnostic computed solely from internal dynamics, without task labels or reference answers:

$$\mathscr{H} = \log(D_{\text{world}}) \cdot \frac{V}{\exp(\varepsilon D_{\text{stim}})}$$

where $D_{\text{world}}$ captures expressive capacity, $D_{\text{stim}}$ captures geometric organization, and $V$ captures information volume preserved during inference.

---

## Code

Our experiments leverage the [**perceptual-manifold-geometry**](https://pypi.org/project/perceptual-manifold-geometry/) package, which provides geometric analysis tools for high-dimensional data manifolds including intrinsic dimension, curvature, density, and topological structure.

```bash
pip install perceptual-manifold-geometry
```

---

## Citation

```bibtex
@misc{ma2026reasoning,
  title={Reasoning emerges from constrained inference manifolds in large language models},
  author={Yanbiao Ma and Fei Luo and Linfeng Zhang and Chuangxin Zhao and Mingxuan Wang and Yinan Wu and Zhe Qian and Yang Lu and Long Chen and Zhao Cao and Xiaoshuai Hao and Ji-Rong Wen and Jungong Han},
  year={2026},
  eprint={2605.08142},
  archivePrefix={arXiv},
  primaryClass={cs.LG},
  url={https://arxiv.org/abs/2605.08142}
}
```

