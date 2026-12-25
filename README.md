# The cyclic entropy inequality for small wedges at different times in general holographic states

**Arhan Canli** (Quantavane). Preprint, version 1.0, 26 December 2026: [`paper/main.pdf`](paper/main.pdf) (source: `paper/main.tex`). Not peer reviewed.

## The question, and whose it is
In a holographic state that does not change in time the entropies of five regions obey the cyclic inequality

    S(A1A2A3) + S(A2A3A4) + S(A3A4A5) + S(A4A5A1) + S(A5A1A2)
        >=  S(A1A2) + S(A2A3) + S(A3A4) + S(A4A5) + S(A5A1) + S(A1A2A3A4A5).

It was found and proved for static states by N. Bao, S. Nezami, H. Ooguri, B. Stoica, J. Sully and M. Walter ([arXiv:1505.07839](https://arxiv.org/abs/1505.07839)). In a state that depends on time the entropy is the area of an extremal surface (V. E. Hubeny, M. Rangamani and T. Takayanagi, HRT). In three bulk dimensions B. Czech and X. Dong ([arXiv:1905.03787](https://arxiv.org/abs/1905.03787)) proved this inequality and many others for simply connected bulks. In four bulk dimensions some static inequalities [fail](https://github.com/arhancanli/quantavane-hrt-entropy-cone-violation), and for the cyclic one the question is open.

## Result
**Theorem 1.** Take a classical state with a four-dimensional bulk and a boundary point *o* such that near *o* the metric differs from that of AdS4 by a relative amount of the order z^p with p > 1, where z is the height. In vacuum gravity with a flat boundary metric and no source near *o* the power is p = 3. Take a disc that is cut into five wedges by radii at different times, where

- the circle of the disc lies at one time, and the radii are spacelike to each other,
- the radii are not too steep (an explicit condition; for five equal wedges all slopes up to 0.90 are allowed),
- no two neighbouring wedges have more than 180 degrees together.

Shrink the disc to *o*. As soon as it is small enough, the cyclic inequality holds with strict sign. **How small depends on the state and on the radii**, and we have no value for it. The areas are

- (a) *maximin areas* (A. C. Wall), with a stated condition at the edges: no energy condition, and nothing is assumed on the rest of the spacetime (it only has to be globally hyperbolic);
- (b) *HRT entropies*, if the null energy condition holds and the conformal metric is smooth up to the boundary. This uses the causality theorem of M. Headrick, V. E. Hubeny, A. Lawrence and M. Rangamani ([arXiv:1408.6300](https://arxiv.org/abs/1408.6300));
- (c) for p >= 2, without an energy condition, the least areas among extremal surfaces that stay near the disc.

**Theorem 2.** The strict inequality is stable: it survives every change of the metric that is small in a norm with the weight z^p, p > 1, and every small change of the edges, also a circle that no longer lies at one time.

**Corollary 3.** The same holds for every combination of areas over star-shaped edges (defined in the paper) in which edges and corners cancel. A strict inequality of this kind, true or false in the vacuum, passes to small regions in every such state.

**Proposition 7.** A limit of the method behind the vacuum case, in which one Killing field is chosen for each region: if the slopes may exceed sin 72° = 0.951 (five equal wedges), no choice of one field serves *all* times with this bound on the slope, however small the times are. Single radii with any slope below one are still allowed in special arrangements, as long as the radii are spacelike to each other. This says nothing against the inequality.

The theorems hold for every odd number m = 2k+1 >= 5 of wedges of which no k neighbours have more than 180 degrees together, with the same condition on the slopes for the groups of k neighbours.

## The idea
A small region sees the vacuum, and in the vacuum the inequality is strict. The idea is simple. The work is to show that nothing else can happen: that the surfaces in the changed metric are near those of the vacuum up to edges and corners, that surfaces deep in the bulk do not have less area, and that the divergences cancel. For maximin areas an isoperimetric argument excludes the deep surfaces, for HRT surfaces the focusing of light rays.

The sign itself is taken from the vacuum, where it is Theorem Q and Corollary R of our preprint [on five wedges of a disc](https://github.com/arhancanli/quantavane-hrt-five-wedges), version 4.0. This paper is worth as much as that one.

## What was known
- *Large* regions at late times in collapsing black branes, the opposite limit: N. Bao and M. Mezei ([arXiv:1811.00019](https://arxiv.org/abs/1811.00019)).
- That the entropy of a small region differs from that of the vacuum by a power of its size, given by the energy density, is well known: J. Bhattacharya, M. Nozaki, T. Takayanagi and T. Ugajin ([arXiv:1212.1164](https://arxiv.org/abs/1212.1164)), D. D. Blanco, H. Casini, L.-Y. Hung and R. C. Myers ([arXiv:1305.3182](https://arxiv.org/abs/1305.3182)), G. Wong, I. Klich, L. A. Pando Zayas and D. Vaman ([arXiv:1305.3291](https://arxiv.org/abs/1305.3291)); after a quench S. Kundu and J. F. Pedraza ([arXiv:1602.05934](https://arxiv.org/abs/1602.05934)).
- Strong subadditivity and monogamy for states that depend on time, and the projection of a surface to a slice along light rays: A. C. Wall ([arXiv:1211.3494](https://arxiv.org/abs/1211.3494)).
- Numerical tests of the five-region inequalities in AdS3-Vaidya: R. J. Caginalp ([arXiv:1905.00544](https://arxiv.org/abs/1905.00544)).
- Equal wedges of a disc and the cyclic inequality for them: G. Grimaldi ([arXiv:2611.41674](https://arxiv.org/abs/2611.41674)), N. Bao and C. Ferko ([arXiv:2608.25287](https://arxiv.org/abs/2608.25287)).

## What is not shown
- One size that serves all states, or anything on discs of a fixed size in a black brane or in a collapse.
- Steeper radii, two neighbours with more than 180 degrees together, general regions.
- Boundary metrics that are not conformally flat near the point, and sources there with p <= 1.
- HRT entropies if the conformal metric is not smooth up to the boundary, in particular for 1 < p < 2, unless the causality property (I) of the paper is known.
- Surfaces that behave worse at the edges than usual are excluded by definition, not by a proof.
- Quantum corrections, and other bulk dimensions.

## Status
Not peer reviewed, and nobody outside the project has checked it. The proofs are written by hand; no program was used, and none tests the theorems. They have not been formalized in a proof assistant. The search for earlier work was small; Section 10 of the paper says where we looked and where not. We are grateful for references. AI tools were used for assistance in all parts of this work: finding and writing the proofs, the literature search, the internal checks and the text. The author takes responsibility for the content.

## Licence
Copyright (c) 2026 Arhan Canli (Quantavane). CC BY 4.0 (`LICENSE`).
