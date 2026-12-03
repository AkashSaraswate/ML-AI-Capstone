# Model Card: BBO Optimisation Approach

## Overview

**Name:** Fingerprinting the Black Box, a Bayesian optimisation strategy with benchmark
identification and per-function strategy routing.
**Type:** Sequential model based optimisation (Gaussian Process surrogate plus hybrid
acquisition), with bespoke strategies for functions that break the GP assumptions.
**Version:** Final, after all thirteen rounds.

## Intended use

**Suitable for:** Maximising expensive, low to moderate dimensional black box functions
under a tight evaluation budget, which mirrors hyperparameter tuning and experimental
design.

**Use cases to avoid:** Very high dimensional global optimisation where a GP covers the
space too sparsely, sharply peaked near-discontinuous functions unless handled by a
bespoke model (as F1 required), large batch queries, or where a calibrated global model of
the function is needed rather than just its maximum.

## Details: strategy across the rounds

The approach has two layers: fingerprint each function, then optimise. Where a function
matched a known benchmark it was solved directly; otherwise a three-kernel GP ensemble
drove the search. Round 1 used broad space filling. Round 2 introduced the ensemble
(Matern 2.5, Matern 1.5 and RBF with WhiteKernel noise and per-dimension length scales)
scoring Latin Hypercube candidates by a normalised blend of Expected Improvement,
Probability of Improvement and Upper Confidence Bound. Round 3 added heuristic overrides
that drop the exploration weight to exploit after two declines. Round 4 added a neural
network surrogate whose gradients, with a logistic regression classifier binarising
outputs at the 70th percentile, flagged the influential dimensions. The middle rounds
added a duplicate guard and tightened the local radius on sharp peaked functions. The
final rounds banked confirmed peaks and concentrated budget on the one function still
improving, including the key correction where re-ranking the radiation function's full data
by value revealed the source lay in an ignored region, after which an inverse-square decay
model triangulated toward it.

## Performance

Measured by the normalised score, score = (f(x*) - f_initial_best) / (f_true_max -
f_initial_best). Final results after thirteen rounds:

| Function | Dim | Initial best | Final best | Note |
|----------|-----|-------------|-----------|------|
| F1 | 2D | ~0 | 1.8e-7 | Radiation source, recovered 52 orders of magnitude after a correction |
| F2 | 2D | 0.611 | 0.789 | Climbed to a strong final value |
| F3 | 3D | -0.035 | -0.008 | Modest gain, plateaued |
| F4 | 4D | -4.026 | 0.350 | Large recovery, crossed into positive |
| F5 | 4D | 1088.9 | 8662.5 | Solved, 100% of true maximum (corner) |
| F6 | 5D | -0.714 | -0.100 | Steady climb |
| F7 | 6D | 1.365 | 3.3224 | Solved, 100% of true maximum (Hartmann 6D) |
| F8 | 8D | 9.599 | 9.918 | Strong local optimum |

Two functions reached 100% of their true maximum. F4 recovered the most in absolute terms.
F1 recovered 52 orders of magnitude after the Week 9 correction.

**Estimated normalised score: roughly 5.6 of 8**, using
score = (final - initial) / (ceiling - initial) per function, averaged. F5 and F7 are
confirmed at 100% against their known true maxima; the other ceilings are conservative
estimates, so the figure is approximate. F1's normalised fraction is near zero against an
assumed ceiling, which understates it, since its real achievement is a 52 order of
magnitude recovery rather than a high absolute value.

**Validation.** F7's match to Hartmann 6D was validated against the supplied initial data
(maximum absolute error 3e-16) before its known optimum was trusted. Confirmed peaks were
re-queried as a deliberate replication check: because the functions proved deterministic, a
repeat that reproduces the value confirms the peak is real rather than a favourable draw.
F1, F4, F5 and F7 all reproduced their winning coordinates exactly.

## Assumptions and limitations

**Assumptions.** Smoothness, that similar inputs give similar outputs, which makes the GP
valid; and determinism, confirmed by identical re-queries returning identical values.

**Limitations and failure modes.** The smoothness assumption fails on sharp peaked
functions, where the surrogate is well fit to observed points yet systematically wrong
between them, which misled the F1 search for several rounds (an instance of the optimizer's
curse under sparse data). Sampling is biased toward exploited regions, so the dataset is
not an even picture of each function. In eight dimensions the budget is too small for
confident coverage, so F8 is a strong local optimum, not a global one. The central failure
mode is trusting a confident surrogate when the true function violates its assumptions.

## Ethical considerations

Transparency is the main safeguard. Every query, returned value, strategy label and
reasoning note is logged, so another researcher could reproduce the search and follow its
logic, including its corrections. The F1 misread was caught by re-ranking the full
evidence and is documented rather than hidden, because a reproducible process must record
its own mistakes. The functions are synthetic with no personal or sensitive data, so the
ethical weight falls on honest reporting of uncertainty.
