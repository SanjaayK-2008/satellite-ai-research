# Critical audit and claim ledger

## How to interpret the audit

An unsupported claim is not automatically false. It means the provided material does not supply the artifacts needed to establish it. The supplied note is a compact project report, not a complete experimental record. Preserve its numbers for traceability while narrowing conclusions to their actual evidential scope. [file:1]

## Claim ledger

| Original claim | Current status | Evidence needed or correction |
|---|---|---|
| 2,000 patches from two datasets | Reported, unreproducible subset | IDs, revisions, crop windows, class counts, selection seed |
| 1,600 training and 400 test tiles | Reported | Group-aware partition list; validation policy |
| MobileNetV2 alpha=0.5 | Partly specified | Framework, exact graph, stem, head, class count, initialization |
| About 0.7M parameters | Approximate and unaudited | Exact trainable/nontrainable counts and dtype inventory |
| 0.65 MB footprint | Ambiguous measurement | Binary size in bytes; specify decimal MB or MiB |
| Less than 5 MB RAM | Not established | Peak working RAM including buffers and runtime |
| 2.1 ms CPU inference | Reported, hardware unspecified | Board, CPU, clock, runtime, threads, timing code |
| Approximately 476 frames/s | Overgeneralized | Correct to reciprocal tile-only throughput unless a frame is one tile |
| Less than 150 mW | Unsupported for the claimed system | Rail-level traces, idle/active distinction, duty cycle |
| 60–70% unusable tiles filtered | Unsupported by shown table | Gating confusion matrix and unusable prevalence |
| Grad-CAM confirms robust features | Unsupported causal interpretation | Maps, controls, perturbation tests, failure-case analysis |
| Flight ready | Not established | Environmental and fault-tolerance qualification |

The entries above refer to claims in the supplied note. [file:1]

## Storage inconsistencies requiring reconciliation

The table gives 2.25 MB for FP32 MobileNetV2 and 0.65 MB for its INT8 version. A literal 700,000 FP32 scalar weights would occupy 2.8 million bytes before metadata. Conversely, 2.25 decimal MB corresponds to 562,500 four-byte scalars if all bytes were weights. “About 0.7M” may be approximate or refer to another graph, but it is not a precise reconciliation.

The INT8 file may contain integer weights, INT32 biases, tensor metadata, quantization scales, alignment padding, and some unquantized values. Therefore neither binary size divided by one byte nor an ideal fourfold compression factor gives an exact parameter count. Recover the artifacts rather than forcing the displayed numbers to agree.

## Mathematical corrections

The salt-and-pepper expression should describe replacement of selected pixel values by low/high intensity values, not arbitrary binary bit swaps. A physical memory bit flip is a different fault model. Dropout of a normalized channel to zero means replacement by that channel's mean in original intensity units; zeroing before normalization means black or a defined zero-signal value. The location of this transform changes the experiment.

The quantizer should specify round-to-nearest and actual backend semantics, not silently use floor. Integer inference conventions distinguish weight and activation ranges and may use per-axis scales. The TensorFlow quantization specification provides explicit ranges and the reconstruction relation. [web:19]

## Reporting corrections

- Replace “less than 0.7% F1 drop” with “a reported 0.7 percentage-point clean F1 difference at the displayed precision.”
- Replace “476 frames per second” with “approximately 476 isolated 64×64 tile inferences per second, derived from reported model-only latency.”
- Replace “0.65 MB of memory” with the actual quantity measured: serialized file, parameter array, or peak runtime allocation.
- Replace “top performance” with the relevant tradeoff: the note's ResNet-18 has the highest clean F1, while INT8 MobileNetV2 has the smallest listed footprint and lowest listed latency. [file:1]
- Replace “prevents catastrophic loss” with severity-specific measurements; the INT8 model still loses 21.3 percentage points from clean to reported band dropout.
- Separate NIR and SWIR. NIR means near-infrared; it is not another name for short-wave infrared.

## Experimental confounders

If only the MobileNet variants received noise augmentation, their advantage over ResNet cannot be attributed to architecture. If CloudSEN12 supplies all cloudy examples and EuroSAT supplies all terrain examples, a classifier may identify dataset origin instead of atmospheric state. If adjacent crops or repeat observations of the same ROI cross partitions, test performance may be inflated by dependence. CloudSEN12 explicitly motivates spatial blocking to reduce such risks. [web:47]

## Priority order

First repair label semantics and partition integrity. Second recover the prediction files and exact metrics. Third measure resource use on a named target. Fourth test whether learned robustness improves the actual downlink decision. Presentation polishing cannot substitute for these steps.

---
Evidence convention: [file:1] denotes the supplied technical note. [web:N] denotes an externally retrieved source identified in document 15. “Reported” means claimed in the note, not independently reproduced. “Derived” means arithmetic or analysis of reported inputs. “Proposed” means a protocol, design, hypothesis, or illustrative assumption that has not been experimentally validated here. Prepared 17 November 2026.
