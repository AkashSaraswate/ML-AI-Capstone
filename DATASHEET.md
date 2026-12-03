# Datasheet: BBO Capstone Query Dataset

This datasheet documents the dataset generated during the Black Box Optimisation capstone
challenge: the eight functions' initial observations plus every weekly query and its
returned value across all thirteen rounds.

## Motivation

This dataset was created for the Imperial College Business School Black Box Optimisation
challenge. It records the complete optimisation history across eight hidden objective
functions: every submitted query vector, every returned objective value, and the evidence
used to guide each successive round. It is not a static dataset but an evolving record, in
which each new observation influenced the next decision. It was created to preserve the
full search process rather than only the final solutions, so that the development of the
strategy, from broad early exploration to targeted later exploitation, can be reviewed and
reproduced. It supports the task of maximising each function's normalised best score by
providing the historical evidence that conditioned the Gaussian Process surrogate each
week.

## Composition

The dataset holds observations for eight independent hidden functions with dimensionality
from 2D to 8D, every input constrained to the unit interval. Each function began with ten
initial observations supplied as NumPy arrays (initial_inputs.npy and
initial_outputs.npy), and one query per function was added each weekly round across
thirteen rounds, giving twenty-three observations per function, 184 input vectors and 184
scalar outputs in total. These are recorded in query_log.csv. Output scales differ
enormously, from near zero on the radiation function (F1) and the sub one range on F2, F3,
F4 and F6, up to roughly 3.3 on F7, around 9.9 on F8, and into the thousands on F5. The
clearest gap is deliberate: sampling is concentrated around promising regions, so large
tracts of the higher dimensional spaces remain unexplored, and the radiation function in
particular was over-sampled in one region and under-sampled in the region that actually
mattered until the data was re-ranked by output value.

The data contains no personal or sensitive information; it is fully synthetic, generated
by mathematical benchmark functions.

## Collection process

Data were collected through the official challenge portal, one query per function per week
with a one-week turnaround for the returned values. The workflow was consistent every
round: review the accumulated history, generate one candidate per function from the
surrogate, validate dimensionality and the unit range and the six decimal format, submit,
record the returned value exactly as received, update the cumulative dataset, and produce
analytical summaries. The query generation strategy evolved as evidence accumulated, from
exploration early to refinement and exploitation later, with each function assessed
independently. Collection spans the thirteen weekly rounds of the capstone.

## Preprocessing and uses

No numerical transformation is applied to the stored records; raw query and response pairs
remain unchanged. Transformations are applied only temporarily during model fitting:
inputs stay on the unit cube, outputs are standardised with a StandardScaler, and for the
radiation function, whose readings span dozens of orders of magnitude, values were compared
on a log scale when triangulating the source. All reported results remain in the original
scale. Intended uses are sequential Bayesian optimisation, study of exploration versus
exploitation, and reproducible analysis. It should not be used to characterise the global
landscape of any function, since the sample is small and biased toward exploited regions,
nor treated as real radiation, chemical or pharmacological data, since the application
framings are illustrative only.

## Distribution and maintenance

The query log and this documentation live in the project's public GitHub repository. The
initial data files and the portal are proprietary to the capstone and are not
redistributed. The dataset is maintained by the author, Akash Saraswate, and is now a
static snapshot following the final round.
