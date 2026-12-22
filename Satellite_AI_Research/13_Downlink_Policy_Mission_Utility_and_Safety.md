# Downlink policy, mission utility, and safe triage

## Why F1 is not enough

A classifier may achieve strong average F1 while discarding a rare useful flood, fire, ship, or calibration observation. Conversely, retaining thin-cloud imagery may be worthwhile for one task and undesirable for another. CloudSEN12's paper explicitly notes that thin-cloud imagery can remain useful for applications such as disaster response or object detection. [web:47]

The supplied note claims 60–70% of unusable tiles are filtered but provides no gating confusion matrix or operational prevalence. That claim cannot be converted directly into 60–70% downlink-byte savings. [file:1]

## Define the utility confusion matrix

Let \(q=P(U=0)\) be unusable prevalence, \(d_u=P(D\mid U=0)\) unusable rejection, and \(d_v=P(D\mid U=1)\) useful false-discard rate. For equal-size independent tiles, the fraction discarded is

\[
P(D)=q d_u+(1-q)d_v.
\]

Useful-tile retention is \(1-d_v\). The beneficial portion of rejection is \(q d_u\); discarded useful data are not a legitimate performance benefit even though they reduce bytes.

Illustrative arithmetic, not a measured mission result: if \(q=0.40\), \(d_u=0.65\), and \(d_v=0.01\), the rejection fraction is 0.266, or 26.6%. Useful data retained are 99%. The beneficial rejected fraction is 26%; the remaining 0.6% of all input tiles are useful observations lost. The original 65% rejection of unusable tiles is therefore not 65% overall savings.

## Byte-aware accounting

Equal tile sizes are often an unrealistic assumption after compression. Use

\[
S_{bytes}=1-\frac{B_{transmitted,policy}}{B_{transmitted,baseline}}.
\]

Match the baseline's codec, telemetry, packetization, thumbnail rules, and observation set. Cloudy tiles may compress differently from textured ground tiles. If only part of a larger image is dropped, the actual file format and packet layout determine whether bytes can be omitted independently.

Report retained useful bytes, lost useful bytes, rejected unusable bytes, and overhead bytes separately. If utility is not proportional to bytes, also report application-weighted value.

## Net energy condition

Proposed accounting:

\[
\Delta E=E_{downlink,baseline}-E_{downlink,policy}
-E_{extra\ compute}-E_{extra\ storage/I/O}.
\]

Positive \(\Delta E\) indicates net savings under the chosen system boundary. Energy can depend on contact opportunities, radio power states, protocol overhead, and storage operations. A saved byte count alone is not a measured battery saving. If compute and downlink occur on different schedules, evaluate their constraints separately as well as their energy sum.

## Three-way policy

A proposed conservative design uses retain, defer, and discard:

- Retain likely useful or high-priority observations.
- Defer ambiguous cases until additional context or ground review is available.
- Discard only confidently low-utility observations under an approved risk ceiling.

Decision thresholds should depend on calibrated utility, not merely maximum scene-class probability. The uncertainty gate must be validated on novel conditions, because overconfidence under shift is precisely where a discard policy is dangerous.

## Budget-constrained scheduling

If each candidate tile has expected utility \(v_i\), bytes \(b_i\), and downlink decision \(a_i\in\{0,1\}\), an idealized scheduling problem is

\[
\max_a\sum_i a_iv_i\quad\text{subject to}\quad\sum_i a_ib_i\le B.
\]

This is a proposed abstraction. It ignores inter-tile scientific context unless utility explicitly captures it. Greedy value-per-byte ranking may be a useful heuristic but is not universally optimal for indivisible observations, dependencies, or mandatory coverage. Preserve scene coherence when isolated tile transmission would make the result unusable.

## Protected exceptions

Proposed non-ML overrides include calibration acquisitions, mandatory geographic coverage, emergency tasking, anomalous sensor diagnostics, and a sampled audit stream of would-be discards. These are governance choices to be approved by the mission, not universal rules.

Keep compact provenance: model hash, threshold version, utility score, uncertainty status, cloud estimate, quality flags, input checksum, and decision reason. Sampling rejected tiles permits ground estimation of false discards and drift, although an unbiased sampling design and adequate sample size are needed.

## Operational acceptance

Evaluate a full observation sequence with realistic storage and downlink opportunities. Compare no filtering, simple heuristic filtering, model-only filtering, and model-plus-abstention under the same budget. Publish the frontier between useful retention and bytes saved. Cloud-filtering mission precedent supports relevance, but no particular saving percentage transfers automatically to this project. [web:20]

---
Evidence convention: [file:1] denotes the supplied technical note. [web:N] denotes an externally retrieved source identified in document 15. “Reported” means claimed in the note, not independently reproduced. “Derived” means arithmetic or analysis of reported inputs. “Proposed” means a protocol, design, hypothesis, or illustrative assumption that has not been experimentally validated here. Prepared 17 November 2026.
