# Preprocessing and sensor degradation models

## Processing contract

Proposed order: load raw tile and validity mask; select bands; align bands if necessary; convert to a declared physical or display range; crop at the intended footprint; apply controlled corruption in that declared range; clip only when specified; normalize; quantize to the deployment input. Keep the reference and firmware implementations numerically comparable.

The note uses ImageNet channel means and standard deviations. Those constants are a preprocessing choice, not proof that satellite radiometry follows the ImageNet distribution. Compare them with training-only statistics and a sensor-aware scaling rule. Never estimate normalization statistics from the final test set. \[file:1]

## Radiometric and spatial alignment

An RGB display product, top-of-atmosphere reflectance, and atmospherically corrected surface reflectance are different inputs. CloudSEN12 includes Level-1C and Level-2A data. Select one coherent pathway for each experiment; mixing them without flags introduces uncontrolled domain variation. \[web:47]

A 64×64 crop at a given ground sample distance is not equivalent to resizing a much larger region into 64×64 pixels. Crop versus resize changes object scale and the cloud mixture represented by a tile. For a common 10 m grid, a 64-pixel side corresponds to 640 m; this is a geometric derivation, not a claim about every band or every derivative.

## Gaussian stressor

\[
\\widetilde X=\\operatorname{clip}(X+\\epsilon,0,1),\\qquad
\\epsilon\\sim\\mathcal N(0,\\sigma^2 I).
]

Proposed normalized-intensity test grid: (\\sigma\\in{0,0.01,0.03,0.05,0.10,0.20}). This is a convenient stress sweep, not an empirically calibrated orbital noise model. Log whether noise is independent across pixels and bands, and report the fraction of values clipped. At large sigma, clipping changes the distribution and introduces saturation effects.

Training may sample a continuous mild range, while evaluation uses fixed severities and separate random draws. Do not tune a distribution after viewing the final test sweep.

## Salt-and-pepper stressor

Let (u\\sim U(0,1)), sampled per spatial pixel or per channel element according to a declared mode:

\[
\\widetilde X\_i=\\begin{cases}
0\&u\_i<p/2\\
1\&p/2\\le u\_i<p\\
X\_i\&u\_i\\ge p.
\\end{cases}
]

Proposed rates: (p\\in{0,0.005,0.01,0.03,0.05,0.10}). Shared spatial masks across RGB simulate a different artifact from independent masks per channel. Save the mask mode. This operator replaces intensities; it is not a bit-flip simulator, despite the note's wording. \[file:1]

## Band dropout

For a declared band (b), set (\\widetilde X\_{:,:,b}=v\_b) before normalization. Test R, G, and B separately, then report their mean and worst result. Choose (v\_b=0) for a zero-signal stressor or (v\_b=\\mu\_b) for mean replacement; these are different experimental conditions. A quantized zero-signal tensor must use the integer value corresponding to the real signal under the input scale and zero point, not automatically the integer byte zero.

Add an explicit missing-band flag only if that flag exists or can be generated reliably in flight. Training with such a flag and testing without it is an invalid deployment comparison.

## More realistic proposed stressors

|Stressor|Proposed operator|Important control|
|-|-|-|
|Signal-dependent noise|Gain-scaled count sampling plus read noise|Calibrate gain and offset from sensor data|
|Fixed-pattern error|Persistent pixel/column offsets|Hold pattern fixed across a sequence|
|Dead/hot pixels|Persistent low/high locations|Separate from independent impulses|
|Gain or bias drift|Per-band affine radiometric transform|Include exposure metadata if available|
|Blur|Declared point-spread or motion kernel|Preserve pixel scale and kernel units|
|Misregistration|Band-dependent spatial displacement|Avoid label interpolation artifacts|
|Codec loss|Actual onboard codec and quality settings|Include encoding time and bytes|
|Weight-memory upset|Controlled deployed-artifact perturbation|Treat as fault injection, not image noise|

These are proposed research extensions. Their physical relevance must be established from the actual camera and electronics; “orbital noise” is too broad a label for an arbitrary synthetic transform.

## Composition and diagnostics

Single-operator tests identify failure mechanisms. Composed tests measure whether the model survives combinations, such as blur plus noise. Train-time and held-out combinations should be listed separately. For each corruption export severity, seed, valid-pixel handling, clipped fraction, basic intensity statistics, and representative paired examples during execution.

If corruption changes the underlying utility, the label may need to change even when the scene identity remains the same. A completely blank image can still inherit its original terrain label for a stress test, but claiming it remains operationally useful would be a separate error.

\---

Evidence convention: \[file:1] denotes the supplied technical note. \[web:N] denotes an externally retrieved source identified in document 15. “Reported” means claimed in the note, not independently reproduced. “Derived” means arithmetic or analysis of reported inputs. “Proposed” means a protocol, design, hypothesis, or illustrative assumption that has not been experimentally validated here. Prepared 17 November 2026.

