# Local pattern frequencies in consecutive avoidance class 10

[简体中文](README.zh-CN.md) · [Mathematical research catalog](https://github.com/puzi12138/math-research)

Choose a permutation of length *n* uniformly among those that avoid the consecutive patterns 123, 132 and 312. Then choose three adjacent entries uniformly among its *n* − 2 windows. As *n* grows, the probabilities that the window has relative order 213, 231 or 321 tend to **1/2, 1/2 and 0**, respectively. In a single random permutation the proportions converge in probability to the same limits.

The frequency of 321 decays as the reciprocal of the natural logarithm of *n*. Its count across an entire permutation has Gaussian fluctuations. At the scale of individual counts, the probabilities on the two parity classes carry different weights.

## Proofs

- [Limiting frequencies and convergence of empirical frequencies](proofs/consecutive-pattern-frequencies/proof.md)
- [The leading constant for the 321 frequency](proofs/consecutive-pattern-frequencies/leading-constant.md)
- [A Lambert W estimate for the 321 frequency](proofs/consecutive-pattern-frequencies/lambert-estimate.md)
- [Gaussian fluctuations of singleton increasing runs](proofs/consecutive-pattern-frequencies/singleton-fluctuations.md)
- [A local limit theorem for singleton runs on their parity lattice](proofs/consecutive-pattern-frequencies/local-limit.md)
- [A parity-weighted local limit theorem for the number of 321 windows](proofs/consecutive-pattern-frequencies/window-321-local.md)
- [The remainder in the opposite-parity probability and a finite certificate](proofs/consecutive-pattern-frequencies/parity-remainder.md)

## Reproducing the counts

The exact enumeration and recurrence checks use the Python standard library. Commands and finite examples appear in the [reproduction guide](proofs/consecutive-pattern-frequencies/checks/README.md).
