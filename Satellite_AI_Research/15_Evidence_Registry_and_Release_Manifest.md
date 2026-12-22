# Evidence registry and release manifest

## Source-access record

The supplied Perplexity session could not be retrieved during preparation. No claim in this dossier relies on unseen session content. The attached PDF was read through its extracted text and user-provided page images. Public sources were searched for dataset definitions, architecture, quantization, robustness evaluation, onboard precedent, and hardware constraints.

This is a targeted review, not an exhaustive systematic survey. Publication dates and bibliographic identities are distinguished from the access date, 17 November 2026. Online documentation is mutable, so a future implementation must pin the relevant revision.

## Evidence registry

### Supplied technical note

[file:1] Space AI Research Group, “Compute-Constrained Onboard Satellite Scene & Cloud Classification under Sensor Noise,” Track 3 technical note. Three-page supplied PDF with two substantive pages. Used for all original reported metrics, dataset-subset claims, training description, device examples, and power/downlink assertions. The note does not supply underlying experimental artifacts. Its due date does not specify a year.

### Dataset evidence

[web:5] Patrick Helber and colleagues, “EuroSAT: A Novel Dataset and Deep Learning Benchmark for Land Use and Land Cover Classification,” arXiv record 1709.00029, retrieved HTML. Supports the 27,000-image, 10-class, 13-band description and the paper's classwise split discussion. Do not confuse a paper's original split with a later library's partition.

[web:6] TorchGeo documentation, “EuroSAT” and “EuroSATSpatial.” Supports the dataset class list, bands, and the documented longitude-based spatial split alternative. Implementation details must be revision-pinned before use.

[web:47] Cesar Aybar and colleagues, “CloudSEN12, a global dataset for semantic understanding of cloud and cloud shadow in Sentinel-2,” Scientific Data 9, article 782, published 24 December 2022. DOI: 10.1038/s41597-022-01878-2. Primary source for cloud semantics, temporal ROIs, dense/scribble/unlabeled subsets, annotation uncertainty, spatial partitioning, and task-dependent utility of thin-cloud imagery. Corrects the journal and abbreviated title in the supplied note.

[web:11] tacofoundation/cloudsen12 dataset card, describing CloudSEN12+ version 1.1.0. Supports the warning that a similarly named hosted resource may be an extended release with different padding and inventory. It is not used to silently replace the original CloudSEN12 experiment.

### Architecture and quantization evidence

[web:17] Mark Sandler, Andrew Howard, Menglong Zhu, Andrey Zhmoginov, and Liang-Chieh Chen, “MobileNetV2: Inverted Residuals and Linear Bottlenecks,” CVPR 2018, pages 4510–4520, CVF Open Access. Primary support for inverted residuals, expansion-depthwise-projection organization, and linear bottlenecks.

[web:19] TensorFlow Lite 8-bit quantization specification, retrieved from an Android-hosted TensorFlow source revision. Supports the affine reconstruction relation, weight/activation ranges, symmetric weights, asymmetric activations, and per-axis/per-tensor distinctions. It is a specified backend scheme, not a universal law for every quantization implementation.

[web:22] Google AI Edge, “Post-training quantization,” retrieved page marked updated 11 November 2026. Supports distinctions among dynamic-range, full-integer, and float16 approaches; representative calibration data; numerical representation; and the current warning that conversion-time PTQ is deprecated in favor of a LiteRT Quantizer pathway. Reproduction should pin software rather than copying old snippets uncritically.

[web:40] Arm CMSIS-NN software-library documentation, version 5.0.0 page. Supports the scope of optimized Cortex-M neural-network kernels and compatibility with the described TensorFlow Lite Micro integer specifications. It does not establish that the supplied model fits a particular board.

### Robustness and mission evidence

[web:32] “Benchmarking Neural Network Robustness to Common Corruptions and Perturbations,” retrieved arXiv HTML. Used for the methodological precedent of testing common-corruption families and severities, not for transplanting ImageNet results to satellites.

[web:46] Dan Hendrycks and Thomas Dietterich, common-corruption robustness project repository accompanying the ICLR 2019 work. Supports benchmark identity, corruption evaluation resources, and the need to preserve definitions when naming aggregate metrics.

[web:20] European Space Agency, “Next artificial intelligence mission selected,” published 4 September 2020. Supports onboard cloud-related downlink reduction as a mission motivation and identifies Myriad 2 in the PhiSat lineage. A mission-planning source should not be overstated as a present-day performance report for this project.

[web:28] ESA Phi-lab, “Phi-sats programme.” Supports the existence of onboard cloud-mask/feature-detection demonstrations. Used for broad programme context only.

[web:45] Google Coral, “M.2 Accelerator with Dual Edge TPU datasheet,” version 1.4. Primary hardware source for example sustained power/latency at stated clocks, typical idle power, model-dependent current transients, software requirements, and thermal considerations. Its benchmark is not the note's exact tile/model configuration and is not used as a direct latency comparison.

## Source conflicts and inventory caution

The retrieved CloudSEN12 paper's abstract gives 49,400 patches, while one body passage gives 49,250, and some partition/count passages do not reconcile transparently. This dossier uses 49,400 only as the abstract's headline description and requires the actual selected release manifest for exact experimental counts. Do not derive a dataset-specific statistical denominator from inconsistent prose alone. [web:47]

Likewise, hosted CloudSEN12+ cards and the original paper concern related but nonidentical resources. Record precisely which source is used. General hardware examples must not be mistaken for measurements of the submitted system.

## What this ZIP contains

Exactly 15 Markdown documents, numbered 01–15. They contain a literature-grounded expansion, critical observations, mathematical formulation, proposed reproducibility and validation protocols, and a numerical audit of the supplied table. All experimental recipes and future tests are explicitly prospective.

The archive does not include training data, checkpoints, inference binaries, flight software, benchmark traces, or new empirical results. No such artifacts were available or generated. The original PDF is not redistributed within the ZIP; it remains the user-provided source.

## Reusable report templates

Result row: run ID; source revision; split hash; task; seed; checkpoint hash; preprocessing hash; operator; severity; class support; macro-F1; useful retention; false-discard rate; interval method; independent group count.

Hardware row: board and part; clock; memory placement; runtime/toolchain; model hash; compiled hash; threads; batch; timing boundary; warm-up; iterations; p50/p95/p99/max; peak RAM; rail; active/idle power; energy/tile; temperature.

Claim row: sentence; evidence class; source or artifact; uncertainty; reproducibility status; approved wording. These are templates for future execution, not filled empirical records.

## Integrity inventory

The following hashes cover documents 01–14 as delivered. Document 15 is intentionally excluded from its own hash list to avoid a circular checksum definition. File sizes are UTF-8 byte counts. ZIP metadata is not part of these content hashes.

| Document | Bytes | SHA-256 |
|---|---:|---|
| 01_README_and_Executive_Synthesis.md | 5627 | `cd8a6619fe8218f26dc005c11f8c70cad917f85b6d12f499b284ab2142771a49` |
| 02_Critical_Audit_and_Claim_Ledger.md | 5583 | `20473bfc43c535d00a3ccba5f127d97f51335f12ea7bc321b43cc09db0034f53` |
| 03_Background_Literature_and_Research_Gaps.md | 5781 | `a8f324accc5ba51e5c7b14ad8fe8241bc66f58f0ee1d0e7645160aa42e3b0b99` |
| 04_Problem_Definition_and_Mathematical_Framework.md | 5160 | `5c31ccf7b0997d82f1b4040c3b65bc650550872015350dd1cf385e050a9f1af5` |
| 05_Datasets_Labeling_and_Leakage_Control.md | 5735 | `7e050568290c8c0e95fee6370336758a4ba4dca317ebd92862f33bfe4b9f2383` |
| 06_Preprocessing_and_Sensor_Noise_Models.md | 5500 | `2ffcdb1d6a5157d81ad5d13446e2b13ae8c61ba9fe43ea8b7f207e09c510e9b2` |
| 07_Architecture_Complexity_and_Memory_Design.md | 5277 | `03a11bd9e0b5bd61290040769b130f40864ae29a89b9e061fd1e240905e5e443` |
| 08_Training_Protocol_and_Reproducibility.md | 5529 | `3ea0bb3e3dbdbc99c3503ffb5235bc1d00a50d368bb4b473dfe7eee58da4dc3d` |
| 09_INT8_Quantization_and_Deployment_Validation.md | 5398 | `22fd2dd72a6113b06e0bc8387278bbeae3e4ddf0d1eab108268b3fa99ea11ccb` |
| 10_Reported_Results_and_Derived_Observations.md | 6460 | `cf30f4ec1e6ba9ee5f3390d2302f7ca46d8b0ef7325cf436c1714b4fa6420112` |
| 11_Evaluation_Statistics_Uncertainty_and_Explainability.md | 5872 | `ddbbc880f126977b28ca1571b39369b32ed355e4bdafe74c56f81626d22c29a2` |
| 12_Hardware_Power_and_Flight_Readiness.md | 5814 | `95250754fb8158f277cd9129600ad99b15029016fe3d7b6bf0ce760fb1a3efe4` |
| 13_Downlink_Policy_Mission_Utility_and_Safety.md | 5307 | `cb1c3584e6db51b204434e6f72f7541665a36b8a8c4554a7bf2dbb1f66d7c575` |
| 14_Experiment_Matrix_Execution_Plan_and_Publication.md | 6798 | `456063a816e1990476edd29e04fd2e418f0ce748ae3ff39d1a996e929723d158` |


## Responsible final wording

A defensible current description is: “We specify a noise-aware, integer-deployable satellite triage research pipeline and audit preliminary figures reported in an initial technical note. Independent model reproduction, on-target resource verification, utility validation, and flight qualification remain future work.” This wording preserves the project's motivation without claiming experiments that have not been run.

---
Evidence convention: [file:1] denotes the supplied technical note. [web:N] denotes an externally retrieved source identified in document 15. “Reported” means claimed in the note, not independently reproduced. “Derived” means arithmetic or analysis of reported inputs. “Proposed” means a protocol, design, hypothesis, or illustrative assumption that has not been experimentally validated here. Prepared 17 November 2026.
