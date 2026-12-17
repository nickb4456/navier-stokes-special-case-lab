# Navier–Stokes special-case lab

**A reproducible note on transient enstrophy in a special family of smooth, unforced periodic flows. This is not a solution, counterexample, or proof of general regularity for the Navier–Stokes Millennium Prize Problem.** No claim of novelty or Lean verification is made.

## What the examples show

On the 2π-periodic torus, start from the divergence-free fields `(sin y, sin x, 0)` and `(sin y, 0, sin x)`. They have equal pointwise speeds and identical squared powers for each signed helical Fourier mode. Their velocity fields and full spectral tensors are **not** the same. Both flows stay smooth. The planar flow's normalized enstrophy is largest at time zero (exactly 1). The shear flow can instead develop much larger transient enstrophy, even though those initial scalar diagnostics agree.

The analytic argument proves that the ratio of the two peak enstrophies can be arbitrarily large within this family. At fixed physical viscosity this is obtained by varying the amplitude, not by holding the initial energy fixed across the sequence. It excludes a uniform multiplicative **prediction** of peak enstrophy from those diagnostics alone, not an upper bound or a criterion with richer inputs.

For angular viscosity ε = 1/4096, the notes derive this all-time enclosure for the shear flow using rational arithmetic and analytic error bounds:

| Quantity | Enclosure |
|---|---:|
| Maximum spatially averaged squared vorticity | [41.32577234106213, 41.32577234106214] |
| Angular time containing every maximizer | [18.1580968092, 18.1580968096] |

No uniqueness of the maximizer is claimed. The verification distinguishes the finite interval through angular time 48 from its analytic tail bound. A deliberately short run through time 18 fails the global test, as it should.

## Read and replay

1. [Initial data, shear reduction, and amplification bounds](proofs/03_matched_shear.md)
2. [Exact finite-time residual enclosure](proofs/06_finite_certificate.md)
3. [All-time peak enclosure and falsification controls](proofs/07_global_peak.md)

From the repository root, use **Python 3.11+**, without `-O`:

```sh
python3 -B numerics/falsify.py
```

This reproduces the saved matched-data, finite-time, and global-peak JSON files using the standard library. The test includes two certificate meshes, a rejected too-short horizon, and polynomial controls. It validates arithmetic for the stated model; it is not a formal verification of the analytic argument. The included CSVs are separate floating-point exploratory outputs, not certificate inputs. To rerun that optional ODE exploration, `numerics/shear.py` uses NumPy and SciPy.

## Scope and prior art

- [Clay Mathematics Institute: official problem statement](https://www.claymath.org/wp-content/uploads/2022/06/navierstokes.pdf)
- [Jeong and Yoneda: vorticity stretching in a 2½-dimensional setting](https://arxiv.org/abs/2012.14621)

The general 3D existence and smoothness problem remains open. Independent mathematical review is welcome.
