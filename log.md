# Research and audit record

## Scope and prior work, 26 December 2026

[PC-13624](https://openrsi.foundation/openrsi-physics/commons/p/PC-013624/) is an expert-review problem. We chose it because the available integrated fluctuation estimate left unresolved whether a very narrow band of momenta could carry the apparent condensate as the side goes to infinity at fixed large dimension. An infrared argument that excludes this possibility would provide a route to ordering independent of the existing contour proof.

* [Biskup, Problem 8.3](https://arxiv.org/pdf/math-ph/0610025#page=70) asks for an infrared bound for the hard-core lattice gas or the zero-temperature Potts antiferromagnet.
* A live issue search found [Kuang, contribution 8771](https://github.com/OpenRSI-Foundation/physics-commons/issues/8771), accepted as AI-checked. Its [versioned proof](https://github.com/fykuang02/open-problem/blob/a7d32fe0aff4f6ea870a573303f600122dcf2b5c/problems/PC-13624/README.md) gives volume-uniform integrated estimates and a staggered lower bound for side lengths up to an exponential scale in dimension. It expressly leaves the passage to fixed dimension and unbounded side length open. We adapted the palette entropy calculation in §§1–3, itself building on [Engbers and Galvin](https://arxiv.org/abs/1101.0840), and added the pointwise argument.
* [Peled and Spinka, Theorems 1.1–1.3](https://arxiv.org/abs/1808.03597) already prove ordering and a stronger classification by geometric methods. Only the optional identification in order §6 invokes that classification.

## Development

A local inverse-transfer construction for independent sets does not directly transfer to proper colorings. A single recoloring needed for the operator identity could be forbidden by horizontal neighbors. We therefore looked at the one-dimensional Fourier profiles forced by site reflections. The axis estimates alone could leave mass on coordinate subspaces. The key to spreading that mass was to use the diagonal reflections as well.

On an ordinary finite torus the putative opposite diagonal wall can be shifted by half a transverse period under reflection. We discarded a direct argument using a separating diagonal on that torus. An adapted period lattice solves the separation problem for one direction, but different directions might initially give different limits. We first considered differentiating a common perturbed pressure. The final proof uses convexity at finite volume instead, comparing the original and adapted shapes for one test at a time. An arbitrarily small sum of positive resolvents supplies enough latitude to approximate and subtract any of the required tests. The two-frequency terms in the denominator ensure a genuine quadratic along diagonals. Removing the perturbation retains all the inequalities in the same limit.

The remaining steps pass from the resulting moment matrices to conditional Poisson kernels, spread mass along an integer basis, integrate against ordinary box kernels, and use the small volume of the two bands left by the palette entropy estimate. Finally we separated the periodic bias states from the potentially nonperiodic extremal representatives.

## Audit

We checked the finite-period character count and both reflection walls, positivity for both signs of the geometric parameter, the uniform simple-pole domination, and the directions of the two pressure inequalities. We rechecked the hard-constraint limit, the disintegration phases, the Fourier multipliers, the product averaging and the integrable box estimate including $d=3$. The entropy argument was checked against the earlier contribution, including the missing boundary strip and the loss per bad edge. We rederived the pole weights and error bounds, the entropy of glued cubes, the conditional laws on the tail and the distinction between local convergence and control of each moving frequency. Independent agent reviews checked the arguments. The completed analytic audit found no unresolved issue within the stated thermodynamic scope.
