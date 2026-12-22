# Research dossier: compute-constrained satellite scene and cloud classification

## Scope and answer in brief

This dossier expands the supplied technical note into a research program for noise-aware satellite image triage. It connects dataset design, lightweight classification, integer deployment, uncertainty, hardware measurement, and mission utility. It is a literature-grounded research synthesis and reproducibility specification, not a newly completed model-training campaign.

The central proposition is worth testing: a narrow MobileNetV2 with full-integer inference may provide a useful compromise between classification quality, storage, and processing cost. MobileNetV2's inverted residuals and linear bottlenecks are established architectural ideas; the particular accuracy, latency, and resource numbers in the supplied note remain reported claims until their artifacts are recovered and audited. [web:17][file:1]

## What was and was not available

Available inputs were a three-page PDF, its extracted text, and public literature/documentation. The PDF contains two substantive pages and a trailing page with a footer. No sample manifest, training repository, checkpoint, deployment binary, prediction file, raw latency distribution, power trace, or Grad-CAM image accompanied it. The supplied Perplexity session link could not be retrieved. Its contents are not inferred or incorporated.

No satellite data were downloaded or processed in this work. No neural network was trained, quantized, evaluated, or run on hardware. Numerical observations in document 10 are calculations on the PDF's table, not independent measurements. This distinction applies throughout the dossier.

## Principal findings

1. The note reports 90.8% clean F1, 0.65 MB footprint, and 2.1 ms latency for its INT8 MobileNetV2. It does not define the F1 averaging scheme, exact processor, corruption severity, or serialized artifact. [file:1]
2. The reported FP32-to-INT8 storage reduction is approximately 3.46 times, while the 5 MB budget is approximately 7.69 times the reported INT8 artifact size. These are different comparisons, not interchangeable compression claims.
3. The reported clean F1 difference is 0.7 percentage points, not strictly less than 0.7 percentage points at the displayed precision. Statistical or operational negligibility has not been demonstrated.
4. Scene category and cloud state are different labels. A forest can be cloudy; corruption can affect any class. A joint dataset must not make source identity a shortcut for the output.
5. CloudSEN12 is a cloud/cloud-shadow annotation resource, not evidence of a native sensor-corrupted scene class. Its paper appeared in Scientific Data in 2022, not Earth System Science Data as the note says. [web:47][file:1]
6. Model storage, working RAM, firmware storage, and total mission memory must be measured separately. INT8 weight size alone cannot establish microcontroller feasibility.
7. The general sub-150 mW statement cannot be transferred to the cited accelerator families. Coral's retrieved module documentation gives materially higher sustained and idle examples, under its own conditions. [web:45]
8. Cloud filtering has mission precedent, but precedent does not validate this model's safety, bandwidth benefit, or flight readiness. ESA identifies Myriad 2 in the PhiSat lineage; that is not the same device as Myriad X. [web:20]

## Reading map: all 15 documents

| Document | Purpose |
|---|---|
| 01 | Scope, evidence boundaries, executive synthesis |
| 02 | Claim-by-claim technical audit |
| 03 | Scientific context, related work, research gaps |
| 04 | Task definitions and mathematical objective |
| 05 | Dataset construction and label governance |
| 06 | Preprocessing and sensor degradation models |
| 07 | Architecture, complexity, memory tradeoffs |
| 08 | Training and reproducibility specification |
| 09 | Quantization and numerical verification |
| 10 | Complete audit of reported observations |
| 11 | Robustness, uncertainty, and statistical evaluation |
| 12 | Hardware, power, and flight-validation plan |
| 13 | Downlink decisions and mission utility |
| 14 | Experiment matrix and execution roadmap |
| 15 | Evidence registry, artifact inventory, release checks |

## Most defensible next milestone

Recover the original experiment artifacts, then reproduce a single FP32-to-INT8 model pair on a group-held-out dataset and one named board. Establish model bytes, peak RAM, end-to-end latency distribution, and useful-tile retention before expanding architecture search. An honest negative result at this stage is more useful than a stronger headline built from incomparable measurements.

## Intended scientific contribution

The proposed contribution is a task-aware evaluation framework: jointly examine corruption severity, integer calibration, operational false discards, and measured hardware cost. None of those concepts alone establishes novelty. A publication must compare against the closest contemporaneous work and show that the integrated study yields a new, reproducible conclusion. This dossier does not claim an exhaustive systematic review or a proven state-of-the-art result.

---
Evidence convention: [file:1] denotes the supplied technical note. [web:N] denotes an externally retrieved source identified in document 15. “Reported” means claimed in the note, not independently reproduced. “Derived” means arithmetic or analysis of reported inputs. “Proposed” means a protocol, design, hypothesis, or illustrative assumption that has not been experimentally validated here. Prepared 17 November 2026.
