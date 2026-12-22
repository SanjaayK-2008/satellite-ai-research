# Evaluation, statistics, uncertainty, and explainability

## Endpoints

Proposed primary endpoints are task dependent. For scene classification use macro-F1 on a frozen geographically held-out test set plus a predeclared aggregate over corruption severities. For triage use useful-tile retention at an allowed transmitted-byte budget, with an explicit false-discard limit. Report both if the project claims both capabilities.

The supplied note reports only unspecified F1 values and does not supply the prediction records needed for confidence intervals or utility analysis. [file:1]

## Classification metrics

For class \(c\),

\[
P_c=\frac{TP_c}{TP_c+FP_c},\quad
R_c=\frac{TP_c}{TP_c+FN_c},\quad
F1_c=\frac{2TP_c}{2TP_c+FP_c+FN_c}.
\]

Macro-F1 is the mean over the declared class set. Weighted-F1 weights by support. Micro aggregation pools counts. Publish the exact averaging and zero-division policy; do not switch the class set when a difficult class has no predictions. Include per-class support and a confusion matrix.

For cloud segmentation also report per-class intersection-over-union and boundary or small-cloud diagnostics where relevant. A tile F1 and pixel F1 are not comparable without an explicit aggregation definition.

## Corruption suite

Common-corruption benchmarking motivates multiple operator families and severities rather than a single noise value. It is a methodological precedent, not a satellite-specific physical model. [web:32][web:46]

Proposed evaluation partitions:

1. Clean, in-distribution data.
2. Seen operator families at new random realizations.
3. Seen families at held-out severities.
4. Unseen families such as blur or radiometric drift.
5. Predeclared compositions.
6. Geographic and temporal shifts.
7. Instrument-derived corruptions if paired measurements exist.

Keep each axis visible. A grand average can hide severe failure under a critical band loss or geographic region. Report clean-to-corruption drop, worst-condition score, and score-versus-severity curves. Do not call an unnormalized arbitrary average “mean corruption error” if it does not use the established benchmark's definition and reference normalization.

## Statistical plan

Use paired comparisons because candidate models see the same tiles and corruption draws. Resample independent groups such as parent ROIs or geographic blocks, carrying all associated crops and dates together. For each bootstrap draw recompute the metric difference, rather than combining separate unpaired intervals. Predeclare the number of bootstrap draws and interval construction; for example, 2,000 draws is a proposed analysis setting, not a guarantee of adequate inference.

Training-seed variation and test-sampling uncertainty answer different questions. Report individual seed results, their dispersion, and group-bootstrap intervals for a designated model or paired procedure. With few independent groups, intervals may be unstable; show group counts and avoid overconfident significance claims. Preserve rare-class support in the analysis plan rather than silently dropping absent classes in bootstrap draws.

Choose a primary comparison and correction or hierarchy for many secondary tests. Do not present whichever of dozens of corruption combinations happens to improve as the prespecified primary finding.

## Calibration and selective prediction

A confident wrong discard is operationally more harmful than an acknowledged ambiguous tile in many missions. Proposed diagnostics include reliability curves, Brier score for binary utility, negative log-likelihood, and expected calibration error with binning specified. ECE depends on bins and is not a complete calibration certificate.

Fit any temperature or utility calibration on held-out non-test data. Compare before and after quantization: integer conversion can change logits and decision boundaries. A scene confidence score is not a utility probability without additional validation.

For abstention, plot error among automatically decided cases against automatic-decision coverage. Retained ambiguous tiles consume storage and downlink, so evaluate this resource cost as well. A reject-all policy has low automatic error but no useful autonomy.

## Explainability protocol

The note says Grad-CAM confirms attention to terrain and cloud edges, but provides no maps or intervention controls. Treat that as an unverified qualitative claim. [file:1]

Proposed analysis pairs clean and corrupted maps, wrong and correct cases, bright urban surfaces, snow-like backgrounds, thin clouds, and missing-band inputs. Test whether salient-region removal changes predictions more than matched random removal. Run parameter-randomization or label-randomization controls where appropriate. Specify the analyzed layer and interpolation method.

For an integer deployment without convenient gradients, compute maps on a matched differentiable reference and label them as reference-model explanations. Do not claim they prove exactly what the compiled integer graph uses. Attribution can suggest hypotheses but cannot establish physical causality or mission safety.

## Required result objects

Preserve per-sample logits, labels, task masks, corruption metadata, group IDs, runtime outputs, and decisions. Every summary table should be reproducible from these objects with a frozen evaluation script. Publish failure categories, not just selected attractive explanations.

---
Evidence convention: [file:1] denotes the supplied technical note. [web:N] denotes an externally retrieved source identified in document 15. “Reported” means claimed in the note, not independently reproduced. “Derived” means arithmetic or analysis of reported inputs. “Proposed” means a protocol, design, hypothesis, or illustrative assumption that has not been experimentally validated here. Prepared 17 November 2026.
