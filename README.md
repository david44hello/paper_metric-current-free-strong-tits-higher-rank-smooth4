# A metric-current-free strong Tits alternative in arbitrary flat rank, smooth nonpositively curved 4-manifolds, and structural obstructions in flat rank three

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))
**Preprint (MathPreprints):** [https://mathpreprints.org/BRQGQ.SMPJC](https://mathpreprints.org/BRQGQ.SMPJC)
**Zenodo (v1):** [https://doi.org/10.5281/zenodo.25552527](https://doi.org/10.5281/zenodo.25552527) (all versions: [https://doi.org/10.5281/zenodo.25552526](https://doi.org/10.5281/zenodo.25552526))
**GitHub (v1):** [https://github.com/david44hello/paper_metric-current-free-strong-tits-higher-rank-smooth4/tree/v1](https://github.com/david44hello/paper_metric-current-free-strong-tits-higher-rank-smooth4/tree/v1)
**Companions:** [Paper 1](https://mathpreprints.org/TNMLC.MDGSW) ([doi:10.5281/zenodo.25537969](https://doi.org/10.5281/zenodo.25537969)) · [Paper 2](https://mathpreprints.org/JMRKW.NVWBM) ([doi:10.5281/zenodo.25542040](https://doi.org/10.5281/zenodo.25542040)) · [Paper 3](https://mathpreprints.org/TBRBP.SXVCL) ([doi:10.5281/zenodo.25545945](https://doi.org/10.5281/zenodo.25545945))

## Abstract

We establish a direct, metric-current-free strong Tits alternative — every subgroup is virtually abelian or contains a nonabelian free subgroup F_2 — for every CAT(0) group in arbitrary flat rank whose irreducible non-Euclidean de Rham factors have Tits components drawn from five broad classes, extend the strong Tits alternative beyond real-analyticity to closed smooth (C^infinity) 4-manifolds of nonpositive curvature without embedded flat 3-submanifolds (and reduce the general smooth case via torus decomposition), and sharpen the structural obstructions in the remaining open regime (irreducible flat rank three with non-admissible 2-dimensional Tits components). First, using a direct Busemann half-plane extraction in place of Kleiner-Lang metric currents and Reshetnyak doubling, together with visual continuity of the type map on metric spherical buildings and a mu-stationarity/martingale closure principle, we prove the strong Tits alternative for every CAT(0) group whose minimal splitting has every non-Euclidean irreducible factor's Tits components (of diameter at least pi) drawn from arbitrary mixtures of five classes: Tits-separable components, arbitrary one-dimensional components (dense branching allowed), metric spherical buildings of arbitrary dimension and thickness (without Tits's linear alternative on building factors), mixed spherical joins of a Tits-separable space with a spherical building, and countable piece-decompositions with Tits-separable pairwise intersections — with no discreteness assumption on factor projections and no geodesic completeness. Second, for closed smooth (C^infinity) 4-manifolds of nonpositive sectional curvature, we prove the strong Tits alternative unconditionally whenever the manifold contains no embedded totally geodesic closed flat 3-submanifold, reduce the general irreducible flat-rank-three smooth case via Bestvina-Feighn torus decomposition to compact metric cut pieces with no interior periodic flat 3-submanifolds (and no properly embedded interior 3-flats) not parallel to the boundary, and construct an explicit closed smooth irreducible rank-one 4-manifold of flat rank three whose 2-dimensional Tits component is Tits-nonseparable, non-building, and non-join (of infinite Tits diameter) yet still satisfies the strong Tits alternative. Third, for any hypothetical counterexample in irreducible flat rank three, we prove a non-proper CAT(0) Jung inequality (theta_M >= arccos(-1/n)), irreducibility of minimal closed convex invariant carriers (in finite geometric dimension, and exclusion of factor-preserved product carriers in general), a martingale amplification lemma yielding a strict circumradius gap rho_S > pi/2 whenever K_0 is empty (in particular for all theta_M < pi), full limit-set orthogonality and 1-dimensional equatorial containment when K_0 is nonempty, exclusion of orthogonal hyperbolic elements, sharp latitude obstructions for spherical join components C_1 * D, structural obstructions for uncountably branching 2-dimensional finite-shape spherical polyhedral complexes, and finite-configuration 2-dimensional CAT(1) bridge diagnostics. No proof in this paper directly invokes Kleiner-Lang metric currents or third-party unrefereed preprints outside our companion series.

## Contents

- `paper/metric_current_free_strong_tits_higher_rank_smooth4_v1.pdf`: compiled PDF (`47` pages, v1).
- `paper/metric_current_free_strong_tits_higher_rank_smooth4.tex`: standalone LaTeX source (self-contained bibliography, no external figures).
- `timestamps/`: cryptographic timestamp proofs (RFC 3161 + OpenTimestamps) committed immediately upon publication.
- `CITATION.cff` and `SHA256SUMS`: citation metadata and file checksums.

## Build

```bash
cd paper
pdflatex -interaction=nonstopmode metric_current_free_strong_tits_higher_rank_smooth4.tex
pdflatex -interaction=nonstopmode metric_current_free_strong_tits_higher_rank_smooth4.tex
pdflatex -interaction=nonstopmode metric_current_free_strong_tits_higher_rank_smooth4.tex
```

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-23 05:05:01 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981282** (`2026-12-23 07:00:14 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->

## Acknowledgments

This work was done overwhelmingly by AI models, under author's supervision and steer, variously using Anthropic's Claude, OpenAI's ChatGPT and Google's Gemini. The author stands behind every result in this paper and assumes full responsibility for its correctness.

## Rights

All rights reserved. Copyright (C) 2026 Dave Goel.
