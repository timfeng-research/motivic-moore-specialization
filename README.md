# Specialization of the mod-2 motivic Moore spectrum in mixed characteristic (0,2) and absolute purity

Working draft · Version 1 · December 7, 2026 · 10 pages

| Author | Affiliation | Email |
| --- | --- | --- |
| Mengzhudong Feng | Instanton AI | [research@timfeng.com](mailto:research@timfeng.com) |
| Haoran Yin | University of Illinois Urbana-Champaign | [hy42@illinois.edu](mailto:hy42@illinois.edu) |

[Paper page](https://www.timfeng.com/research/motivic-moore-specialization) · [PDF](https://github.com/timfeng-research/motivic-moore-specialization/releases/download/v1/paper-v1.pdf) · [LaTeX source](https://github.com/timfeng-research/motivic-moore-specialization/releases/download/v1/source-v1.zip) · [Version 1 release](https://github.com/timfeng-research/motivic-moore-specialization/releases/tag/v1)

## Integral absolute purity for the motivic sphere

**Together, these two papers prove the integral absolute purity conjecture for the motivic sphere under strict log resolution. For every closed immersion of regular Noetherian schemes, the canonical purity map for the integral sphere is an equivalence.**

[GitHub guide to the two absolute purity papers](https://github.com/timfeng-research/research/blob/main/series/absolute-purity.md)

The first paper proves sphere purity away from mixed characteristic (0, 2) and reduces the remaining case to η-completeness of the mod-2 Moore spectrum. The second paper establishes that completeness and applies the reduction.

1. [*Integral motivic cohomology and the absolute purity conjecture for the sphere*](https://www.timfeng.com/research/motivic-absolute-purity) — [Theorem B, p. 2](https://www.timfeng.com/research/motivic-absolute-purity/paper-v1.pdf#page=2) and [Proposition 9.3, p. 13](https://www.timfeng.com/research/motivic-absolute-purity/paper-v1.pdf#page=13).
2. [*Specialization of the mod-2 motivic Moore spectrum in mixed characteristic (0,2) and absolute purity*](https://www.timfeng.com/research/motivic-moore-specialization) — [Theorem 6.3 and Corollary 6.4, p. 9](https://www.timfeng.com/research/motivic-moore-specialization/paper-v1.pdf#page=9).

## Specialization in mixed characteristic (0, 2)

Over a rank-one valuation ring of mixed characteristic (0, 2) whose fraction field has finite 2-cohomological dimension, Theorem 1.1 gives a uniform vanishing bound for the specialization of the mod-2 motivic Moore spectrum. Under the characteristic-2 resolution hypothesis, Theorem 6.3 gives the vanishing of the inverse limit of its η-tower on every separated finite-type scheme over the integers localized at 2.

[Two-paper collection on motivic sphere purity](https://www.timfeng.com/research/absolute-purity-motivic-sphere)

## How the conjecture arose

For a closed immersion $i: Z \hookrightarrow X$ of regular Noetherian schemes with normal bundle $N_i$, the conjecture says the canonical map $\mathrm{Th}(-N_i)\otimes i^*\mathbf{1}_X\to i^!\mathbf{1}_X$ is an equivalence. Thus the normal bundle determines the exceptional inverse image of the sphere along $Z$.

Grothendieck’s conjecture in SGA 5 asked how étale cohomology detects a regular closed subscheme. For torsion coefficients invertible on the base, Gabber proved that a regular immersion of codimension c gives a degree shift by 2c and a Tate twist by c in the Gysin isomorphism. This supplied the arithmetic model for absolute purity. [The history of SGA 5](https://comptes-rendus.academie-sciences.fr/mathematique/articles/10.5802/crmath.841/)

Morel and Voevodsky’s homotopy purity theorem (1999) gives a geometric picture. When Z and X are smooth over a common base, collapsing the complement of Z in X gives the Thom space of the normal bundle. Déglise’s Conjecture B asks for the stable sphere analogue for regular closed pairs, including arithmetic pairs that do not share such a smooth base. Déglise, Jin and Khan constructed the canonical map using motivic fundamental classes. [Morel–Voevodsky](https://numdam.org/item/PMIHES_1999__90__45_0/) · [Déglise, Conjecture B](https://arxiv.org/pdf/1111.4203#page=22) · [Déglise–Jin–Khan](https://arxiv.org/abs/1805.05920)

Déglise, Fasel, Jin and Khan established absolute purity for the rational motivic sphere (2021). In November 2026, Jin proved sphere purity after inverting the residue characteristics. At a point of residue characteristic p, that result allows division by p. The integral conjecture asks for the same equivalence while retaining the p-primary information. [The rational sphere](https://arxiv.org/abs/2005.10147) · [Jin, away from the characteristic](https://arxiv.org/abs/2611.41079)

## The strict log resolution hypothesis

Hypothesis 1.1 concerns an integral excellent Noetherian scheme P and a nowhere dense closed boundary B containing its singular locus. At every point of B with residue characteristic p > 0, assume the residue field k is F-finite, meaning that k has finite degree over its subfield of pth powers. The hypothesis gives a projective birational map Y → P that is an isomorphism off B. The scheme Y is regular, and the reduced inverse image of B is a strict normal-crossings divisor: locally its branches are cut out by distinct regular parameters. [Paper I, Hypothesis 1.1](https://www.timfeng.com/research/motivic-absolute-purity/paper-v1.pdf#page=2)

On December 6, 2026, Bhargav Bhatt and János Kollár released an anonymous Lean development on resolution of singularities. They reported that the code compiled and cautioned that the LLM-generated expositions might not faithfully describe the formal statements. Section 2 of the overview names strictLogResolutionTheorem as Theorem A and defines strict log resolution in Definition 2.1.4. The two working drafts take the geometric resolution statement as a hypothesis throughout. [Bhatt and Kollár’s release notice](https://www.math.ias.edu/~bhatt/resolutions/) · [Resolution Lean overview, §2](https://www.math.ias.edu/~bhatt/resolutions/overview.pdf#page=17)

In the first paper, resolution supplies regular models on which cohomology with support can be computed along the boundary. In the second, Lemma 6.1 uses the characteristic-2 case in its valuation argument. The resulting η-completeness theorem for the mod-2 Moore spectrum meets the criterion in Proposition 9.3 of the first paper. Corollary 6.4 then gives integral sphere purity for every closed immersion of regular Noetherian schemes under the stated hypothesis. [Paper I, Proposition 9.3](https://www.timfeng.com/research/motivic-absolute-purity/paper-v1.pdf#page=13) · [Paper II, Lemma 6.1](https://www.timfeng.com/research/motivic-moore-specialization/paper-v1.pdf#page=7) · [Paper II, Corollary 6.4](https://www.timfeng.com/research/motivic-moore-specialization/paper-v1.pdf#page=9)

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
