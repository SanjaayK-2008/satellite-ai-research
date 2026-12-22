# INT8 quantization and deployment validation

## Representation

A common affine quantizer uses

\[
q=\operatorname{clip}(\operatorname{round}(r/s)+z,q_{min},q_{max}),
\qquad \widehat r=s(q-z).
\]

Scale \(s\) must be positive. Rounding ties, saturation, and accumulator behavior are backend-specific and must be matched in tests. TensorFlow's specification distinguishes symmetric per-axis/per-tensor integer weights from potentially asymmetric activations; it gives weight range [-127,127] and activation range [-128,127] for the stated scheme. Do not transfer these exact conventions to every backend without checking. [web:19]

The supplied note instead prints a floor-like mapping and a single universal integer range. Treat that as an abbreviated description, not a deployable numerical specification. [file:1]

## Quantization modes are not interchangeable

- Weight/dynamic-range compression can leave float interfaces or computations.
- Full-integer quantization calibrates activations and weights for supported integer execution.
- Quantization-aware training introduces simulated quantization during optimization and may recover quality if post-training conversion fails.

Google documentation describes these distinctions and representative calibration data. It also now flags its older conversion-time PTQ pathway as deprecated. Pin a historical environment if reproducing old converter code, or implement a current supported workflow and validate the same numerical contract. [web:22]

## Proposed calibration experiment

Construct calibration data only from non-test material, preserving deployed preprocessing:

| Arm | Composition | Question |
|---|---|---|
| C0 | Clean, class-balanced tiles | Reference activation ranges |
| C1 | Clean plus mild seen corruptions | Robustness without extreme range inflation |
| C2 | Clean plus broad severity mixture | Saturation versus resolution tradeoff |
| C3 | Mission-frequency-weighted samples | Match expected operational distribution |

Use the same source images and sample budget where possible so composition is the isolated variable. Proposed budgets of 100, 250, and 500 examples are experimental choices; Google describes representative datasets of roughly 100–500 samples in its documented pathway, not a universal sufficiency guarantee. [web:22]

Do not calibrate on final test pixels. Preserve the calibration manifest because changing only calibration data can change integer predictions.

## Conversion sequence

1. Export the exact selected FP32 checkpoint with frozen evaluation behavior.
2. Verify framework-versus-float-runtime predictions before quantization.
3. Fold compatible operations only through a documented exporter/backend.
4. Collect calibration ranges and generate the integer artifact.
5. Inspect tensor dtypes, scales, zero points, and operator coverage.
6. Compile for the target, retaining all compiler warnings and placement reports.
7. Compare reference integer predictions with on-target predictions.
8. Measure complete memory, timing, and energy only after correctness passes.

Successful file conversion alone does not prove integer-only execution, accelerator placement, or acceptable quality. Explicitly list CPU fallback, float islands, and preprocessing performed outside the accelerator.

## Numerical diagnostics

At each selected layer compare FP32 output with dequantized integer output using mean absolute error, maximum absolute error, and saturation fraction. Cosine similarity can help identify direction changes but is unreliable for near-zero tensors. Define signal-to-quantization-noise ratio only when the signal and error energies permit a meaningful value:

\[
SQNR=10\log_{10}\frac{\sum_i x_i^2}{\sum_i(x_i-\widehat x_i)^2}.
\]

An infinite value from zero observed error is a diagnostic case, not proof of universal equivalence.

At the output compare predicted labels, calibrated probabilities if available, per-class recalls, utility thresholds, and disagreement concentrated near decision boundaries. A small macro-F1 change may hide a large increase in false discards of rare valuable tiles.

## Input/output contract tests

Maintain paired real and integer test vectors for black, white, per-band means, representative tiles, band dropout, and boundary intensity values. Assert shape, layout, signedness, and preprocessing equivalence. For an affine input, quantize the real normalized value using its declared scale and zero point. Do not reinterpret unsigned camera bytes as signed INT8 without conversion.

## Acceptance gates

Proposed gates: no undocumented float fallback; task quality within a predeclared margin; no unacceptable increase in useful-tile discard; exact or tolerance-bounded agreement between exported and target integer execution; measured RAM/time within board limits. If PTQ fails, try improved calibration or QAT as new versioned experiments. Do not keep retuning until a final test set happens to improve.

---
Evidence convention: [file:1] denotes the supplied technical note. [web:N] denotes an externally retrieved source identified in document 15. “Reported” means claimed in the note, not independently reproduced. “Derived” means arithmetic or analysis of reported inputs. “Proposed” means a protocol, design, hypothesis, or illustrative assumption that has not been experimentally validated here. Prepared 17 November 2026.
