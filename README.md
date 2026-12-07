# Specialization of the mod-2 motivic Moore spectrum in mixed characteristic (0,2) and absolute purity

Working draft · Version 1 · December 7, 2026 · 10 pages

| Author | Affiliation | Email |
| --- | --- | --- |
| Mengzhudong Feng | Instanton AI | [research@timfeng.com](mailto:research@timfeng.com) |
| Haoran Yin | University of Illinois Urbana-Champaign | [hy42@illinois.edu](mailto:hy42@illinois.edu) |

[Paper page](https://www.timfeng.com/research/motivic-moore-specialization) · [PDF](https://github.com/timfeng-research/motivic-moore-specialization/releases/download/v1/paper-v1.pdf) · [LaTeX source](https://github.com/timfeng-research/motivic-moore-specialization/releases/download/v1/source-v1.zip) · [Version 1 release](https://github.com/timfeng-research/motivic-moore-specialization/releases/tag/v1)

## Integral absolute purity for the motivic sphere

**Together, these two papers prove the integral absolute purity conjecture for the motivic sphere under strict log resolution. For every closed immersion of regular Noetherian schemes, the canonical purity map for the integral sphere is an equivalence.**

The first paper proves sphere purity away from mixed characteristic (0, 2) and reduces the remaining case to η-completeness of the mod-2 Moore spectrum. The second paper establishes that completeness and applies the reduction.

1. [*Integral motivic cohomology and the absolute purity conjecture for the sphere*](https://www.timfeng.com/research/motivic-absolute-purity) — [Theorem B, p. 2](https://www.timfeng.com/research/motivic-absolute-purity/paper-v1.pdf#page=2) and [Proposition 9.3, p. 13](https://www.timfeng.com/research/motivic-absolute-purity/paper-v1.pdf#page=13).
2. [*Specialization of the mod-2 motivic Moore spectrum in mixed characteristic (0,2) and absolute purity*](https://www.timfeng.com/research/motivic-moore-specialization) — [Theorem 6.3 and Corollary 6.4, p. 9](https://www.timfeng.com/research/motivic-moore-specialization/paper-v1.pdf#page=9).

## Specialization in mixed characteristic (0, 2)

Over a rank-one valuation ring of mixed characteristic (0, 2) whose fraction field has finite 2-cohomological dimension, Theorem 1.1 gives a uniform vanishing bound for the specialization of the mod-2 motivic Moore spectrum. Under the characteristic-2 resolution hypothesis, Theorem 6.3 gives the vanishing of the inverse limit of its η-tower on every separated finite-type scheme over the integers localized at 2.

## Reading guide

- [Theorem 1.1, p. 1](https://www.timfeng.com/research/motivic-moore-specialization/paper-v1.pdf#page=1). The uniform specialization bound over a rank-one valuation ring of mixed characteristic (0, 2).
- [Proposition 2.1, p. 2](https://www.timfeng.com/research/motivic-moore-specialization/paper-v1.pdf#page=2). The affine generic-fiber estimate grows with slope one in the Krull dimension.
- [Framed specialization, p. 4](https://www.timfeng.com/research/motivic-moore-specialization/paper-v1.pdf#page=4). Section 4 computes specialization using a smooth affine lift.
- [Stabilization, p. 5](https://www.timfeng.com/research/motivic-moore-specialization/paper-v1.pdf#page=5). Section 5 passes to the stable category to prove Theorem 1.1.
- [Theorem 6.3 and Corollary 6.4, p. 9](https://www.timfeng.com/research/motivic-moore-specialization/paper-v1.pdf#page=9). Vanishing of the η-tower supplies the missing mixed-characteristic case. Corollary 6.4 gives integral absolute purity under strict log resolution.

## Citation

Mengzhudong Feng and Haoran Yin. *Specialization of the mod-2 motivic Moore spectrum in mixed characteristic (0,2) and absolute purity*. Working draft, version 1, December 7, 2026. [Citation metadata](https://github.com/timfeng-research/motivic-moore-specialization/blob/v1/CITATION.cff).

```bibtex
@misc{fengyin2026moorespecialization,
  author = {Feng, Mengzhudong and Yin, Haoran},
  title = {Specialization of the mod-2 motivic {Moore} spectrum in mixed characteristic (0,2) and absolute purity},
  year = {2026},
  note = {Working draft, version 1, December 7, 2026},
  url = {https://github.com/timfeng-research/motivic-moore-specialization/releases/tag/v1}
}
```

## Build

Unpack the source archive and run `latexmk -pdf -halt-on-error main.tex` with TeX Live. The bibliography is included in `main.tex`.
