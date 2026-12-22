# Architecture, arithmetic complexity, and memory design

## Candidate architecture and scope

The supplied note proposes MobileNetV2 with width multiplier alpha=0.5 and an INT8 post-training representation. The exact graph is absent. Reconstructing it requires the implementation, head, class count, channel-rounding rule, stride choices, and checkpoint source. A width multiplier alone is not a complete model specification. [file:1]

MobileNetV2's defining block expands a narrow representation, applies depthwise spatial filtering, then projects into a narrow linear bottleneck. Residual shortcuts connect compatible narrow states. A generic statement that the network uses depthwise-separable convolution misses these important details. [web:17]

## Arithmetic derivation

For an output feature map of size \(H_o\times W_o\), dense convolution with kernel width \(k\), \(C_i\) input channels, and \(C_o\) output channels needs approximately

\[
MAC_{dense}=H_oW_ok^2C_iC_o.
\]

Depthwise followed by pointwise convolution needs approximately

\[
MAC_{sep}=H_oW_o(k^2C_i+C_iC_o).
\]

The ratio for that simplified pair is

\[
\frac{MAC_{sep}}{MAC_{dense}}=\frac1{C_o}+\frac1{k^2}.
\]

This is not the complete cost of a MobileNetV2 expansion block. Its expansion and projection pointwise convolutions, residual additions, nonlinearities, and memory transfers must be counted. State whether a profiler counts one multiply-accumulate as one or two operations.

## Width and resolution

Shrinking width generally reduces channel-mixing cost, but layers are often rounded to hardware-friendly channel counts. Some implementation stages may not scale identically. Reducing input resolution lowers spatial work but may remove narrow rivers, roads, cloud edges, or small targets. Compare width and resolution by measured mission quality, not theoretical MACs alone.

Proposed compact sweep: widths 0.35, 0.5, 0.75 and tile sides 32, 64, 96, constrained to variants supported by the chosen implementation. Do not execute the full cross-product until a baseline is verified. More architecture trials increase selection bias and resource cost.

## Memory is several budgets

\[
R_{peak}=R_{live\ activations}+R_{scratch}+R_{runtime}
+R_{stack/heap}+R_{I/O}+R_{other}.
\]

This is an accounting framework; allocation overlap and placement depend on runtime. Some weights may execute from nonvolatile storage, while other systems copy them into RAM. Record actual placement rather than adding the serialized file size to every RAM estimate.

A 64×64×3 input contains 12,288 scalar values. At one byte per value it needs 12,288 bytes; at four bytes it needs 49,152 bytes. This is input storage only. Expanded intermediate features, residual lifetimes, alignment, and image buffering can be much larger. The note's 0.65 MB artifact therefore cannot establish peak RAM feasibility. [file:1]

## Proposed architecture comparison

| Candidate | Purpose | Control needed |
|---|---|---|
| ResNet-18 | Familiar high-capacity reference | Same training and preprocessing |
| Fully specified small residual network | Compact dense-kernel comparator | Publish every stage, no ambiguous “ResNet-8” label |
| MobileNetV2 FP32 | Isolate architecture before quantization | Same weights as quantized pair |
| MobileNetV2 full INT8 | Test deployed tradeoff | Verify all supported operations |
| Small hand-designed depthwise CNN | Test whether complexity is necessary | Matched tuning budget |
| Non-neural cloud/brightness baseline | Expose easy dataset shortcuts | Clearly mark task limitations |

A conventional spectral cloud method that uses unavailable bands is not an equivalent RGB edge baseline. It can still be a richer-input reference if that distinction is explicit. CloudSEN12 provides several cloud-detector outputs, but their tasks and input assumptions differ. [web:47]

## Output-head choices

A global-pooling scene head is inexpensive but loses pixelwise cloud geometry. A small segmentation decoder supports cloud fractions and mixed tiles but raises activation memory and latency. A coverage-regression head is another proposed compromise; validate calibration and behavior on small clouds. Report total multihead cost, not encoder-only size.

## Architecture acceptance record

For each graph record parameter counts, nontrainable state, weight dtypes, output shapes, MAC estimate, serialized bytes, compiled bytes, live activation peak, scratch usage, unsupported operators, and on-target latency. CMSIS-NN provides optimized Cortex-M kernels, but availability of a library does not guarantee that a particular model fits or meets a deadline. [web:40]

Select the Pareto set across clean quality, worst-condition quality, useful retention, RAM, time, and energy. A single “best model” claim hides which tradeoff is being optimized.

---
Evidence convention: [file:1] denotes the supplied technical note. [web:N] denotes an externally retrieved source identified in document 15. “Reported” means claimed in the note, not independently reproduced. “Derived” means arithmetic or analysis of reported inputs. “Proposed” means a protocol, design, hypothesis, or illustrative assumption that has not been experimentally validated here. Prepared 17 November 2026.
