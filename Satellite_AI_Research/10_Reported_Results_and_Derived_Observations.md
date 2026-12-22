# Reported results and derived observations

## Provenance and limits

The first seven columns below reproduce the supplied note's reported table. The remaining columns are calculated from those displayed numbers. They are not newly measured results. Corruption severity, F1 averaging, dataset membership, and exact hardware are unspecified, so the table cannot establish cross-study superiority or deployment feasibility. [file:1]

| Model                      |   Reported MB |   Reported ms |   Clean F1 % |   Gaussian F1 % |   Impulse F1 % |   Band loss F1 % |   Calculated tiles/s |   Mean corrupted F1 % |   Worst reported F1 % |   Clean-to-worst drop pp |
|:---------------------------|--------------:|--------------:|-------------:|----------------:|---------------:|-----------------:|---------------------:|----------------------:|----------------------:|-------------------------:|
| ResNet-18                  |         44.7  |          18.4 |         93.1 |            64.2 |           58   |             51.5 |                54.35 |                 57.9  |                  51.5 |                     41.6 |
| Custom ResNet-8 FP32       |          4.8  |           5.1 |         89.4 |            71.5 |           68.3 |             62   |               196.08 |                 67.27 |                  62   |                     27.4 |
| MobileNetV2 alpha=0.5 FP32 |          2.25 |           4.2 |         91.5 |            78.4 |           74.1 |             70.1 |               238.1  |                 74.2  |                  70.1 |                     21.4 |
| MobileNetV2 alpha=0.5 INT8 |          0.65 |           2.1 |         90.8 |            77.9 |           73.6 |             69.5 |               476.19 |                 73.67 |                  69.5 |                     21.3 |

## Quantization-pair audit

Using only the reported MobileNet pair:

| Quantity | Derived value | Interpretation |
|---|---:|---|
| FP32/INT8 artifact-size ratio | 3.4615× | Reported binary-size comparison |
| Relative artifact-size reduction | 71.11% | Relative to reported FP32 size |
| Budget/artifact ratio | 7.6923× | 5 MB divided by reported 0.65 MB |
| Apparent artifact headroom | 4.35 MB | Not a peak-RAM measurement |
| FP32/INT8 latency ratio | 2.00× | Same-platform comparability unverified |
| Clean F1 loss | 0.7 percentage points | 91.5 minus 90.8 |
| Relative clean F1 reduction | 0.765% | 0.7 divided by 91.5 |
| Gaussian F1 loss | 0.5 percentage points | 78.4 minus 77.9 |
| Impulse F1 loss | 0.5 percentage points | 74.1 minus 73.6 |
| Band-loss F1 loss | 0.6 percentage points | 70.1 minus 69.5 |

Rounding in the source limits precision; extra digits show arithmetic, not measurement certainty. The source says the clean decline is less than 0.7%, but the displayed scores differ by exactly 0.7 percentage points. Relative percent and percentage points should not be mixed. [file:1]

## Robustness observations

The INT8 model's clean-to-corruption drops are 12.9 points for Gaussian, 17.2 for impulse noise, and 21.3 for band dropout. Its reported band-loss F1 is approximately 76.54% of its clean F1. These are useful descriptions of the table, not proof that the noise is severe in a physically calibrated sense.

The reported unweighted mean over the three corruption columns is 73.67% for INT8 MobileNetV2 and 74.20% for FP32 MobileNetV2. This averaging gives equal weight to three unspecified conditions. It is not a deployment-frequency-weighted expected score, not an integral over severity, and not the macro-F1 recomputed from pooled predictions.

Compared with ResNet-18, INT8 MobileNetV2 has 2.3 points lower reported clean F1, but 13.7, 15.6, and 18.0 points higher reported F1 in the three listed corruption columns. The note does not establish that training augmentation and tuning were matched, so architectural causality cannot be inferred. [file:1]

Within the printed table, INT8 MobileNetV2 exceeds the custom ResNet-8 on all four F1 columns while having smaller reported storage and latency. This is table-level dominance under the stated columns, not confirmation that it dominates a properly tuned residual family on independent data.

## Throughput and full-scene scaling

The reciprocal of 2.1 ms is about 476.19 tile inferences per second. For a proposed illustrative 1024×1024 image partitioned into nonoverlapping 64×64 tiles, there are 256 tiles. At the same isolated per-tile latency, model-only serial inference would take 537.6 ms, or approximately 1.86 such images/s before overhead.

For nonoverlapping tiling with padding,

\[
N_{tiles}=\lceil H/64\rceil\lceil W/64\rceil.
\]

For overlap, crop extraction and boundary rules change the count. End-to-end throughput also includes input transfer, preprocessing, decision logic, compression, and storage. Thus 476 tile/s cannot be reported as 476 large satellite frames/s.

## Conditional energy example

If active inference power really were 150 mW and duration really were 2.1 ms at the same measurement boundary, their product would be 0.315 mJ per tile. This is a conditional calculation, not validation of either input or board energy. Host baseline, camera, I/O, and regulator losses are excluded unless explicitly measured.

## What cannot be recovered

Rounded F1 values do not reveal confusion matrices, accuracy, class supports, confidence intervals, seed variation, corruption rates, or gating outcomes. The 400-tile test count does not imply 400 independent units if crops share parent scenes. Macro-F1 is not a binomial proportion, so an accuracy-style interval cannot simply be attached to 90.8%.

## Artifacts needed to convert claims into evidence

Recover per-tile ground truth and predictions, partition manifests, exact corruption seeds and severities, model hashes, timing distributions, hardware/runtime metadata, binary sizes, allocator records, and rail-level power logs. Until then, retain the designation “reported preliminary results” in every abstract and presentation.

---
Evidence convention: [file:1] denotes the supplied technical note. [web:N] denotes an externally retrieved source identified in document 15. “Reported” means claimed in the note, not independently reproduced. “Derived” means arithmetic or analysis of reported inputs. “Proposed” means a protocol, design, hypothesis, or illustrative assumption that has not been experimentally validated here. Prepared 17 November 2026.
