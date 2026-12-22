# Training protocol and reproducibility specification

## Status and experimental unit

Everything in this document is a proposed execution protocol. It is not the recovered recipe used to produce the PDF's results. The original note states dynamic noise injection but omits optimizer, schedule, initialization, exact epochs, class weighting, and seeds. Those omissions prevent faithful reproduction. [file:1]

Treat a training run as the combination of dataset revision, partition hash, architecture hash, training configuration, random seed, software environment, and initialized checkpoint. Changing any one produces a different experimental unit.

## Initial baseline recipe

The following is a deliberately modest starting configuration, subject to validation-only tuning:

```yaml
status: proposed_not_executed
task: scene_classification
input:
  height: 64
  width: 64
  channels: 3
  corruption_domain: unit_interval_before_normalization
model:
  family: mobilenet_v2
  width_multiplier: 0.5
  num_classes: derive_from_frozen_label_map
  initialization: record_checkpoint_hash_or_random
training:
  seeds: [17, 29, 43, 71, 101]
  optimizer: AdamW
  learning_rate: 0.0003
  weight_decay: 0.0001
  batch_size: 32
  max_epochs: 100
  early_stopping_patience: 12
  selection_metric: validation_macro_f1
  final_test_selection: forbidden
augmentation:
  clean_probability: 0.5
  corrupted_probability: 0.5
  corruption_family_weights: [1, 1, 1]
```

The seed list and numeric hyperparameters are suggested values, not source-established optima. With a small dataset, run variance and split variance may dominate apparent gains. If a pretraining checkpoint at the chosen width is unavailable, do not silently substitute a different model or claim pretrained initialization.

## Training phases

1. Validate labels, partitions, image ranges, and transforms before loading a large model.
2. Overfit a tiny training-only subset as a software diagnostic. This is not a test score.
3. Train a clean FP32 baseline with no synthetic corruption.
4. Train a matched noisy FP32 model under the same epoch and tuning budget.
5. Compare on clean validation and predeclared corruption validation conditions.
6. Freeze architecture, preprocessing, weights, and threshold-selection rules.
7. Quantize the selected pair and repeat validation checks.
8. Run the final test once under the frozen evaluation manifest; preserve all per-tile outputs.

If final testing exposes a bug, fix it transparently and version the evaluation. Do not conceal repeated test-driven selection as one independent evaluation.

## Fairness across baselines

Use identical source splits, crops, normalization policy, augmentation availability, and tuning budget. Report both training time and approximate total search cost. A larger model trained without noise is not a controlled test of whether a smaller architecture is intrinsically more robust.

For pretrained models, compare a frozen-head phase and full fine-tuning only if the same opportunity is given to relevant baselines. Report whether pretrained statistics are preserved or updated, especially when small batches make normalization behavior unstable.

## Augmentation labels and random streams

Use independent random streams for sampling, geometric transforms, noise families, severity, and evaluation corruption. Synthetic masks should never cross sample boundaries accidentally. Rotation and flipping are proposed augmentations only where they preserve the declared label and mission geometry assumptions. For geospatial applications, metadata such as sun direction may need corresponding transformation.

Keep the underlying semantic class for scene-noise stress testing, but derive utility labels consistently with any corruption that actually removes information. Do not train a utility head to mark all artificially destroyed images as useful merely because their clean parents were useful.

## Logging and checkpoint retention

For every epoch retain training/validation losses by task, per-class validation counts, clean and stress metrics, learning rate, elapsed time, and data-loader exceptions. Save the selected checkpoint and the rule that selected it. Hash optimizer state if exact continuation matters. Checkpoints alone do not preserve the dataset ordering or preprocessing.

Store configuration alongside the model rather than relying on a notebook's hidden state. Record package versions, accelerator and driver, deterministic settings, and any operations known to remain nondeterministic. A seed is necessary for traceability but insufficient to promise bitwise equivalence across software stacks.

## Minimal reproducibility exit criteria

A second environment should reproduce the selected checkpoint's predictions within a documented numerical tolerance. A second training seed should produce the same qualitative ordering or expose uncertainty. The final report should distinguish single-checkpoint evaluation variation, training-seed variation, and geographic partition variation. None can be reconstructed from a single rounded F1 number.

---
Evidence convention: [file:1] denotes the supplied technical note. [web:N] denotes an externally retrieved source identified in document 15. “Reported” means claimed in the note, not independently reproduced. “Derived” means arithmetic or analysis of reported inputs. “Proposed” means a protocol, design, hypothesis, or illustrative assumption that has not been experimentally validated here. Prepared 17 November 2026.
