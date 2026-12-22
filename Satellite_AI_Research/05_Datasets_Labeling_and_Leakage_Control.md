# Datasets, labels, and leakage control

## Source resources and release control

EuroSAT contains 10 land-use/land-cover classes and 27,000 images; the supplied note uses six named categories. Record the restriction explicitly and preserve original-to-local label mappings. Do not call a six-class subset the full EuroSAT benchmark. TorchGeo also exposes a longitude-based spatial split alternative; use its definition only with a pinned dataset implementation and manifest. \[web:5]\[web:6]\[file:1]

CloudSEN12's original paper describes multitemporal, globally distributed Sentinel imagery, different annotation-quality subsets, and cloud/cloud-shadow semantics. A retrieved Hugging Face card concerns CloudSEN12+, an extension with its own version and padding choices. CloudSEN12 and CloudSEN12+ must not be silently treated as one release. \[web:47]\[web:11]

## Proposed atomic record

Every selected tile should have the following metadata, stored in a machine-readable manifest during execution:

|Field|Meaning|
|-|-|
|sample\_id|Stable local identifier|
|dataset\_name/revision|Exact upstream source and release|
|parent\_scene\_id / roi\_id|Grouping units for leakage control|
|acquisition\_time|Temporal grouping and shift analysis|
|crop\_window|Row, column, height, width in source raster|
|bands / processing\_level|Actual spectral and radiometric inputs|
|scene\_label|Present only where valid supervision exists|
|cloud\_fractions|Derived from valid labeled mask pixels|
|utility\_label / rule\_version|Mission-specific target and provenance|
|annotation\_quality|Dense, sparse/scribble, or absent|
|spatial\_block / split|Partition assignment made before augmentation|
|source\_hash|Integrity of the actual selected asset|
|exclusion\_reason|Missing metadata, invalid pixels, ambiguity, etc.|

Avoid publishing sensitive metadata if mission policy restricts it; preserve an auditable controlled-access version.

## Partition policy

The original note reports 1,600 training and 400 test tiles but no validation allocation. A proposed minimal repair reserves a validation subset within the 1,600 non-test examples; for example, target 1,280 training, 320 validation, and 400 test examples. These are target counts, not a license to break geographic groups to achieve exact numbers. Publish realized group counts and label distributions. \[file:1]

For CloudSEN12, all dates and all crops belonging to a parent ROI stay in one partition. Also respect the release's spatial grouping or construct explicit nonoverlapping geographic blocks. For EuroSAT, use available geospatial information or a documented spatial split. If coordinates cannot be recovered for an RGB derivative, report that limitation and do not assert geographic independence. CloudSEN12's paper explicitly uses spatially stratified blocking because random partitioning can violate independence. \[web:47]

## Derived cloud labels

For a dense valid mask (M), compute each category fraction as

\[
f\_j=\\frac{\\sum\_i 1\[M\_i=j]}{\\sum\_i1\[M\_i\\ \\mathrm{is\\ valid}]}.
]

Thresholds for useful/unusable tiles must be declared as design choices. For example, a demonstration may mark high thick-cloud fraction as unusable, retain a boundary interval as ambiguous, and evaluate alternative thresholds. Do not represent illustrative cutoffs as physical universal constants. Thin cloud can still preserve application-relevant information; the original dataset paper discusses application dependence explicitly. \[web:47]

Never treat unknown or unlabeled pixels as clear. Sparse scribbles do not provide a dense cloud fraction without an additional, validated inference step.

## Shortcut detection

A dangerous mixed dataset assigns all terrain labels to EuroSAT and all cloud labels to CloudSEN12. Differences in rendering, compression, processing level, geographic coverage, or crop scale could expose the source. Proposed controls:

1. Evaluate clear and cloudy examples within CloudSEN12 alone.
2. Train a source-identity probe to quantify distinguishability.
3. Match processing levels, band order, numeric ranges, and crop footprint.
4. Report per-source and per-region metrics.
5. Include a leave-source-out test only where the target label has compatible support in each source.
6. Compare source-balanced sampling with unconstrained sampling.

A source probe near chance does not prove all shortcuts are absent, but strong probe performance warns that source identity is available to the classifier.

## Sampling, annotation, and exclusions

Freeze selection before training. Count unique parents as well as tiles, because 2,000 crops from a few scenes do not provide 2,000 independent geographic observations. Record class imbalance, cloud-fraction distributions, valid-pixel ratios, seasons, and geographic regions. Exclude corrupt files by a predeclared rule, not after observing model errors.

If manual utility labels are added, use at least independent annotation and adjudication for a challenging subset, report disagreement, and distinguish subjective utility from cloud semantics. Recover upstream licenses and redistribution conditions from the exact release before distributing any pixels. This dossier includes no dataset imagery and makes no blanket license claim.

\---

Evidence convention: \[file:1] denotes the supplied technical note. \[web:N] denotes an externally retrieved source identified in document 15. “Reported” means claimed in the note, not independently reproduced. “Derived” means arithmetic or analysis of reported inputs. “Proposed” means a protocol, design, hypothesis, or illustrative assumption that has not been experimentally validated here. Prepared 17 November 2026.

