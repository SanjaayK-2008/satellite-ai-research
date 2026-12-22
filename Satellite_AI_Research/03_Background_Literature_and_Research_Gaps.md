# Scientific background, related work, and research gaps

## Three problems that should remain distinct

Land-use/land-cover classification assigns semantic scene categories. Cloud understanding identifies thick cloud, thin cloud, and cloud shadow, often pixel by pixel. Onboard triage chooses what to retain, defer, compress, or transmit under resource limits. A useful triage system may use the first two outputs, but it is not equivalent to either benchmark task.

EuroSAT was introduced as a Sentinel-2 land-use/land-cover benchmark with 27,000 geo-referenced images, 10 classes, and 13 spectral bands. RGB derivatives are convenient but do not preserve the full multispectral measurement. The original benchmark's classwise random split and a mission's geographic generalization question are different evaluation settings. [web:5]

CloudSEN12 provides global, multitemporal imagery with annotations for cloud-related semantics and auxiliary assets. Its paper's abstract describes 49,400 image patches; its methods discuss label-quality subsets and geographic grouping. Not every patch should be treated as having an equally complete dense annotation. Pin the actual release and metadata rather than assuming every headline sample is supervised. [web:47]

## Lightweight architecture context

MobileNetV2 uses inverted residual connections between narrow bottlenecks, lightweight depthwise filtering in expanded representations, and linear projections at narrow layers. The architecture paper motivates these choices in terms of representation and mobile efficiency. It does not establish a universal latency or power number across processors, nor validate the note's alpha=0.5 configuration on satellite imagery. [web:17]

Depthwise-separable convolution reduces theoretical arithmetic compared with a dense convolution, but hardware speed depends on kernels, layout, memory movement, and operator support. Accordingly, the architecture family is a candidate, not proof of the proposed embedded timing budget.

## Quantization context

Full-integer quantization estimates tensor ranges from representative inputs and maps computation to integer kernels where supported. Weight-only or dynamic-range compression is not identical to integer-only deployment. Google documentation distinguishes these methods and requires representative data for full-integer calibration. [web:22]

The retrieved Google page now warns that conversion-time post-training quantization is deprecated in favor of conversion to float LiteRT followed by LiteRT Quantizer. Historical TensorFlow converter examples should therefore be pinned to the environment in which they are used rather than presented as timeless current instructions. This dossier specifies numerical checks independently of a single changing API. [web:22]

## Robustness context

Common-corruption benchmarks examine performance over multiple degradation types and severity levels. The ImageNet-C line of work provides an evaluation pattern, not a realistic satellite sensor simulator. Its corruption results cannot be transferred numerically to EuroSAT or CloudSEN12. The relevant lesson is to predefine corruption families and severity sweeps and to test withheld shifts. [web:32][web:46]

Synthetic Gaussian noise, impulses, and channel loss are useful controlled stressors. They do not by themselves establish resilience to radiation, optical degradation, thermal drift, onboard codec artifacts, or changes in atmosphere and geography. A flight-relevant study should establish a mapping from each simulated operator to a measured or justified instrument condition.

## Onboard AI precedent

ESA's PhiSat work demonstrates the relevance of onboard cloud-related data selection. ESA identifies Intel Movidius Myriad 2 in the PhiSat lineage, including the PhiSat-1 precedent and proposed subsequent apps. This supports the mission motivation, not the feasibility of substituting arbitrary commercial accelerators without qualification. [web:20][web:28]

## Research gaps to test

1. Calibration versus corruption: Does calibrating the integer model on mild sensor degradations reduce integer saturation without damaging clean separability?
2. Objective mismatch: Does optimizing macro-F1 preserve useful observations as reliably as a cost-sensitive triage objective?
3. Dataset shortcuts: Does a mixed-source result survive same-source clear/cloudy testing and leave-region-out evaluation?
4. Quantization interaction: Are robustness gains retained after integer conversion, or concentrated in the FP32 model?
5. Systems tradeoff: Does faster inference save mission energy after tiling, preprocessing, storage, and host overhead?
6. Safe uncertainty: Can abstention reduce erroneous discards enough to justify extra retained bytes?
7. Resource realism: Can the complete graph meet peak RAM and tail-latency limits on a specified device, not just a desktop runtime?

## Literature review boundaries

This is a targeted primary-source review supporting the supplied project. It is not a complete census of all remote-sensing architectures or current satellite payloads. A final paper should add a formal search strategy, inclusion criteria, nearest competing methods, and sensor-matched studies. Any claim of novelty should be made only after that additional review and the proposed experiments.

---
Evidence convention: [file:1] denotes the supplied technical note. [web:N] denotes an externally retrieved source identified in document 15. “Reported” means claimed in the note, not independently reproduced. “Derived” means arithmetic or analysis of reported inputs. “Proposed” means a protocol, design, hypothesis, or illustrative assumption that has not been experimentally validated here. Prepared 17 November 2026.
