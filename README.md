# Navier–Stokes special-case lab

**A reproducible result for a special family of smooth, unforced periodic flows. This is not a solution or counterexample to the Navier–Stokes Millennium Prize Problem. No claim of novelty or Lean verification is made.**

## Result

On the 2π-periodic torus, compare divergence-free initial data (sin y, sin x, 0) and (sin y, 0, sin x). The two fields have equal pointwise speeds and equal squared powers in each signed helical Fourier mode, but not the same velocity or full spectral tensor. Both flows remain smooth. The planar flow’s normalized enstrophy peaks at 1 at time zero; the matched shear can have much larger transient enstrophy.

The analytic bounds allow the ratio of peaks to grow without bound within this family. At fixed physical viscosity this is achieved by varying the amplitude, not by holding the initial energy of the sequence fixed. This rules out a uniformly multiplicatively accurate prediction of peak enstrophy from these diagnostics alone; it does not rule out an upper bound or a criterion with richer inputs.

At angular viscosity ε = 1/4096, the shear’s all-time normalized peak lies in **[41.32577234106213, 41.32577234106214]**. Every maximizer lies in the angular-time interval **[18.1580968092, 18.1580968096]**; uniqueness is not claimed.

## Proof and replay

[Download the complete proof and replay archive](navier-stokes-special-case-replay.zip). Extract it and run python3 -B numerics/falsify.py from the extracted folder using Python 3.11+ without optimization. It reproduces the matched, finite, and global-peak JSON evidence using the standard library. The archive includes the derivations, two certificate meshes, a too-short-horizon control that correctly fails, and a time-tail bound. The exploratory CSVs are not inputs to the certificate. The replay checks arithmetic, not the analytic derivation in a proof assistant.

## Context

- [Clay Mathematics Institute: official problem statement](https://www.claymath.org/wp-content/uploads/2022/06/navierstokes.pdf)
- [Jeong and Yoneda: related vorticity-stretching work](https://arxiv.org/abs/2012.14621)
