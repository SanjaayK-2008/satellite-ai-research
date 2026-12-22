# Problem definition and mathematical framework

## Inputs and output semantics

Proposed input: an image tile \(X\in[0,1]^{H\times W\times B}\), initially \(H=W=64\), \(B=3\). Metadata \(m\) may include sensor mode, acquisition time, exposure, processing level, and valid-pixel mask. Do not use a metadata variable that leaks a target or is unavailable onboard.

Define separate outputs:

- Scene label \(y_s\): a class within a declared terrain taxonomy.
- Cloud composition \(y_c\): thick, thin, shadow, and clear fractions or pixel masks.
- Corruption state \(y_n\): known synthetic operator and severity during controlled experiments, not automatically an observed natural label.
- Mission utility \(y_u\): whether a tile is useful for a declared application.
- Decision \(a\): retain, defer/review, or discard according to mission policy.

EuroSAT and CloudSEN12 support different native supervision. A joint task requires explicit derived labels and missing-label masks, not a fictitious common annotation scheme. [web:5][web:47]

## Two recommended task tracks

Track A is scene classification under image corruption. Train and evaluate on the declared EuroSAT classes, report clean and corrupted scene F1, and make no claim that this alone detects clouds.

Track B is cloud-aware triage. Use CloudSEN12 masks to derive cloud composition or utility labels. Compare a direct tile classifier with a small segmentation/coverage estimator. If both tracks share an encoder, evaluate whether multitask learning improves or harms each task separately.

A single mutually exclusive class list that mixes “Forest” and “Cloud” is an optional baseline only. It cannot express that an image contains both, and the semantic loss must be acknowledged.

## Corruption distribution

Let \(k\) identify an operator family and \(\eta\) its severity and random realization:

\[
\widetilde X=\mathcal N_k(X;\eta),\qquad
k\sim\pi_{\mathrm{train}},\quad \eta\sim P_k.
\]

The clean case must have explicit nonzero probability. Keep separate training, validation, and final evaluation random streams. Exact test corruption arrays should be regenerated from a frozen deterministic manifest.

## Multitask objective

A proposed objective with missing-label masks is

\[
\mathcal L= m_s\lambda_s\mathcal L_s
+ m_c\lambda_c\mathcal L_c
+ m_u\lambda_u\mathcal L_u
+\lambda_r\mathcal R(\theta).
\]

Here \(m_j\in\{0,1\}\) indicates available supervision. Normalize each term by the number of examples with that label, not by the whole batch. Choose loss weights on validation data. Report gradient or performance imbalance rather than assuming all tasks are compatible.

For a simpler initial study, optimize one task at a time. This lowers the risk that cross-dataset effects are mistaken for multitask benefits.

## Actual system constraints

The PDF mixes model size with a RAM requirement. Replace that ambiguity with independent constraints: [file:1]

\[
S_{\mathrm{artifact}}\le S_{\max},\quad
R_{\mathrm{peak}}\le R_{\max},\quad
T_{p99}\le T_{\max},\quad
E_{\mathrm{tile}}\le E_{\max}.
\]

The exact maxima must be mission approved. A 5 MB model-file ceiling does not imply a 5 MB RAM ceiling or vice versa. Distinguish hard deadlines from percentile service objectives; p99 is not a worst-case execution-time proof.

## Robustness objective and tradeoffs

Proposed distributionally cautious model selection:

\[
\min_\theta \sum_{k,s}w_{k,s}\mathbb E[\mathcal L_{k,s}]
+\gamma\max_{(k,s)\in\mathcal K_{val}}\mathbb E[\mathcal L_{k,s}].
\]

This is an experimental objective, not a demonstrated optimum. Larger worst-case weight may sacrifice clean performance or overfit a small validation stress set. Compare it to ordinary mixed-corruption training under the same compute budget.

## Decision theory

Let \(p=P(U=1\mid X,m)\). If discarding a useful tile costs \(C_{DU}\) and retaining an unusable tile costs \(C_{RU}\), expected losses are

\[
L_D=C_{DU}p,\qquad L_R=C_{RU}(1-p).
\]

Under only these two costs, discard when

\[
p<\frac{C_{RU}}{C_{DU}+C_{RU}}.
\]

This derived rule assumes calibrated utility probability and fixed costs. Rare-event missions, dynamic downlink budgets, and storage congestion require richer policies. Scene-class softmax confidence is not automatically a calibrated probability of usefulness.

## Hypotheses and falsifiability

Specify before training whether the primary endpoint is corrupted macro-F1, useful-tile retention at a byte budget, or energy per useful delivered observation. Predeclare a noninferiority margin for clean performance and a false-discard ceiling. A method that cannot satisfy those endpoints should be reported as unsuccessful even if one benchmark score improves.

---
Evidence convention: [file:1] denotes the supplied technical note. [web:N] denotes an externally retrieved source identified in document 15. “Reported” means claimed in the note, not independently reproduced. “Derived” means arithmetic or analysis of reported inputs. “Proposed” means a protocol, design, hypothesis, or illustrative assumption that has not been experimentally validated here. Prepared 17 November 2026.
