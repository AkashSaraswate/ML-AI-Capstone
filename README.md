# Fingerprinting the Black Box

**Identifying and optimising eight unknown functions under a tight query budget.**

Imperial College Business School · Professional Certificate in ML and AI · BBO Capstone

![Results dashboard](results_dashboard.png)

## Results at a glance

Across 13 weekly rounds and 104 queries (one per function per week), the campaign solved
two functions at their true maximum and made strong, documented progress on the rest.

| Function | Dim | Initial best | Final best | Normalised | Status |
|----------|-----|-------------|-----------|-----------|--------|
| F1 | 2D | ~0 | 1.8e-7 | see note | Recovered 52 orders of magnitude after a correction |
| F2 | 2D | 0.611 | 0.789 | ~0.46 | Climbed to a strong final value |
| F3 | 3D | -0.035 | -0.008 | ~0.77 | Near the likely ceiling of zero |
| F4 | 4D | -4.026 | 0.350 | ~0.73 | Large recovery into positive |
| F5 | 4D | 1088.9 | 8662.5 | **1.00** | **Solved, 100% of true max** |
| F6 | 5D | -0.714 | -0.100 | ~0.86 | Steady climb toward zero |
| F7 | 6D | 1.365 | 3.3224 | **1.00** | **Solved, 100% of true max (Hartmann 6D)** |
| F8 | 8D | 9.598 | 9.918 | ~0.80 | Strong near-ceiling value |

**Estimated normalised score: roughly 5.6 of 8**, where score = (final - initial) / (ceiling
- initial). F5 and F7 are confirmed at 100% against their known true maxima. The other
ceilings are conservative estimates and the figures should be read as approximate. The F1
normalised fraction is near zero against an assumed ceiling of order one, which understates
the result: F1's achievement is the 52 order of magnitude recovery shown on the log-scale
panel above, not its absolute value.

## Non technical explanation (about 100 words)

Imagine eight hidden machines, each with a few dials. Turn the dials and a machine returns
a single score, but you never see inside it and every test costs you. The goal is to find
the dial settings that score highest, using as few tests as possible. This project does
that with Bayesian optimisation: after each test it builds a statistical guess of how each
machine behaves, then picks the most promising setting to try next. It also tries to
recognise each machine, because if one is a known problem the answer can be looked up. Over
thirteen rounds it solved two machines outright and made strong progress on the rest.

## Documentation

- [Datasheet](DATASHEET.md) — the query dataset: motivation, composition, collection, uses.
- [Model card](MODEL_CARD.md) — the optimisation approach: intended use, strategy, performance, limitations.
- [Notebook](BBO_capstone.ipynb) — the full method, all 13 rounds of data, and results.
- [Query log](query_log.csv) — every submitted point and the value returned, all 13 weeks.

## Inputs and outputs

Each function takes one point in the unit hypercube, every coordinate between zero and one,
submitted as a hyphen separated six decimal string (for example
0.201690-0.150011-0.476874 for a 3D function). The output is a single scalar. All eight
functions are maximisation problems; where the real objective is a minimisation it is
negated so higher is better.

## Technical approach

Two layers: fingerprint, then optimise.

**Fingerprinting.** Each function is compared against known optimisation benchmarks. This
paid off on F7, which matched Hartmann 6D almost exactly: validated by a maximum absolute
error of 3e-16 between the benchmark formula and the supplied initial data. Its known
global optimum was then submitted directly, reaching the true maximum in one query.

**Gaussian Process ensemble.** Where a function resists identification, three kernels
(Matern 2.5, Matern 1.5, RBF) are averaged, with disagreement folded into the uncertainty,
scoring Latin Hypercube candidates by a normalised hybrid of Expected Improvement,
Probability of Improvement and Upper Confidence Bound. The exploration weight anneals down
as the budget is spent, and a duplicate guard prevents re-proposing a tested point.

**Validation and replication.** F7's identity was validated against held-out initial data
before being trusted. Confirmed peaks were deliberately re-queried, not just to hold the
score but as a replication check: a deterministic function returns an identical value, so a
repeat that matches confirms the peak is real rather than a lucky draw. F1, F4, F5 and F7
all reproduced their winning coordinates exactly, confirming determinism.

**Bespoke handling.** F5 climbs monotonically to the domain corner, so its maximum is at
all ones. F1 is a sharp radiation source, not a smooth surface; it is handled by an
inverse-square decay model that triangulates the source from the strongest readings, after
an early misread was corrected by re-ranking the full dataset by value.

## The F1 story: catching a mistake

For several weeks the radiation search anchored on recent near-zero readings and circled
the wrong region, leaving F1 near the bottom of the leaderboard. Re-ranking the entire
dataset by value, rather than by recency, revealed that a point from the initial data was
dramatically stronger than anything being queried. Aiming there, and triangulating with a
decay model, drove the reading from roughly 1e-59 to 1.8e-7 over the final rounds, a
recovery of 52 orders of magnitude. This is documented rather than hidden, because a
transparent process must record its own corrections.

## Setup

```
pip install numpy scipy scikit-learn matplotlib pandas
```

The `initial_data/` folder is not committed (data is proprietary to the challenge). Create
it with one subfolder per function, each holding `initial_inputs.npy` and
`initial_outputs.npy`, then run the notebook top to bottom.

## Contact

Akash Saraswate
