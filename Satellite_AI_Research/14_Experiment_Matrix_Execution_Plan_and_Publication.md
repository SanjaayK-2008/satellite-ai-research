# Experiment matrix, execution plan, and publication blueprint

## Scope and priority

This plan converts the note into testable research without inventing completed experiments. The first deliverable should be a reproducible baseline and integrity report. Expansion to multispectral inputs or temporal attention is contingent on that baseline, not a substitute for it. The supplied note lists those extensions but supplies no experiments for them. [file:1]

## Proposed experiment matrix

| ID | Controlled change | Primary endpoint | Main confounder to control |
|---|---|---|---|
| E00 | Recover original graph/data artifacts | Reproducibility status | Missing revisions |
| E01 | Clean FP32 versus noise-trained FP32 | Corrupted macro-F1 | Unequal training budgets |
| E02 | Fixed versus sampled severity | Severity generalization | Seen/test severity overlap |
| E03 | Individual versus mixed operators | Worst-condition quality | Different clean fractions |
| E04 | FP32 versus PTQ from same checkpoint | Quality/resource delta | Export mismatch |
| E05 | Clean versus corruption-aware calibration | Integer robustness | Different sample counts |
| E06 | PTQ versus QAT | Quality at equal artifact budget | Extra optimization time |
| E07 | Matched compact architectures | Quality/latency/RAM frontier | Unmatched tuning effort |
| E08 | Random versus geographic split | Generalization gap | Different class support |
| E09 | Mixed-source versus same-source task | Shortcut exposure | Incompatible labels |
| E10 | RGB versus added NIR/SWIR | Utility gain per cost | Resolution and radiometry |
| E11 | Single-frame versus temporal design | Utility/energy tradeoff | Sequence leakage |
| E12 | Forced decisions versus abstention | Useful retention versus bytes | Calibration/test reuse |
| E13 | Target-board integration | End-to-end p99 and RAM | Timing only invoke() |
| E14 | Sequence mission simulation | Net useful delivered value | Unrealistic equal bytes |
| E15 | Fault injection and shadow mode | Safe recovery and false discards | Untested exceptional states |

E00–E09 and E12–E14 form a strong core study. E10, E11, and E15 require additional data, engineering access, and mission context. Not all rows should be expanded into a full factorial search.

## Staged execution and exit gates

### Stage 1: evidence recovery and data governance

Recover artifacts listed in document 02. Resolve dataset releases, licenses, and label semantics. Freeze parent-level partitions and create a data card. Exit only when no known parent/crop overlap remains and the task can be computed without hidden labels.

If original artifacts are unavailable, explicitly relabel the project as a new implementation inspired by the note. Do not describe later differences as reproduction failures of an unspecified original system.

### Stage 2: baseline and controlled augmentation

Run E01–E03 with a small fixed tuning budget. Verify transform ranges and noise semantics. Save predictions for clean and stress validation sets. Exit when the pipeline passes unit tests and training is stable across multiple seeds, or document why it is not.

### Stage 3: integer conversion

Execute E04 and E05; attempt E06 only if PTQ misses the predeclared quality margin. Validate float export before debugging integer behavior. Exit when all target operations and numeric contracts are understood, not merely when a converter produces a file. Google documentation distinguishes full integer and dynamic-range workflows and warns about current API migration. [web:22]

### Stage 4: generalization and decisions

Run E08, E09, and E12. Audit source shortcuts and geographic errors. Fit thresholds on non-test data, then freeze. Exit when the selected policy meets the mission-approved useful-retention requirement with uncertainty reported.

### Stage 5: systems and mission evidence

Measure E13 and E14 on one exact board. Include scene tiling, buffers, host power, and packet assumptions. Remain in shadow mode before destructive actions. Exit to a flight-qualification effort only after system-level review.

## Proposed unit tests

- Zero-severity corruption equals the uncorrupted tile within declared numerical precision.
- Gaussian clipping statistics are logged; NaNs and invalid masks are rejected predictably.
- Salt-and-pepper rate matches the configured mode statistically over many pixels.
- Band loss affects only the chosen channel and respects pre/post-normalization semantics.
- Training and test parent-ID sets are disjoint.
- Cloud fractions sum to one over valid dense labels within tolerance.
- Quantize/dequantize mappings match backend boundary cases.
- On-target output agrees with the reference artifact within a declared tolerance.
- Gating matrix and byte accounting can be rebuilt from decision logs.
- Unknown metadata or a failed inference enters a mission-approved safe path.

## Publication structure

Proposed sections: mission motivation and task separation; data/label provenance; corruption and integer methodology; controlled baseline comparisons; calibration ablation; geographic generalization; hardware/energy measurements; utility tradeoff; limitations and operational safety.

Proposed figures: dataset grouping diagram, exact preprocessing pipeline, score-versus-severity curves, resource Pareto plots, paired FP32/INT8 disagreement analysis, useful-retention versus bytes frontier, and complete timing/power traces. Generate them only from released numeric records. This dossier contains no fabricated experimental plots.

## Negative results and stop conditions

Stop architecture expansion if dataset provenance cannot support the task. Stop deployment claims if peak RAM or tail time misses the budget. Stop destructive triage if false discards exceed the approved ceiling. Publish when corruption-aware calibration degrades clean performance, QAT fails to help, or random-split gains disappear spatially. These outcomes identify the real limits of the approach.

## Release checklist

A defensible research release contains code, environment lock, dataset manifests where allowed, label rules, checkpoints, integer binaries, predictions, evaluation scripts, hardware details, and raw resource traces. The present package is documentation for that release; it does not contain or substitute for those unproduced artifacts.

---
Evidence convention: [file:1] denotes the supplied technical note. [web:N] denotes an externally retrieved source identified in document 15. “Reported” means claimed in the note, not independently reproduced. “Derived” means arithmetic or analysis of reported inputs. “Proposed” means a protocol, design, hypothesis, or illustrative assumption that has not been experimentally validated here. Prepared 17 November 2026.
