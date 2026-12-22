# Hardware benchmarking, power, and flight readiness

## Evidence boundary

The supplied note names STM32H7, Cortex-M55, Myriad X, and Coral Edge TPU while reporting one CPU latency and a general sub-150 mW assertion. These names refer to different levels of abstraction: MCU family, processor core, VPU product, and accelerator family. They are not a single hardware target. The note does not identify which device produced the measurements. [file:1]

A specific MCU part's SRAM and clock, its memory placement, the runtime's scratch needs, and board peripherals all matter. Do not infer memory capacity from an architecture name such as Cortex-M55. CMSIS-NN provides optimized kernels for Cortex-M, but kernel availability is only one deployment requirement. [web:40]

## Power evidence that changes the interpretation

Coral's retrieved dual-Edge-TPU module datasheet gives example sustained MobileNet v2 power for one Edge TPU of 0.6 W at 125 MHz, 0.9 W at 250 MHz, and 1.4 W at 500 MHz, with corresponding reported example latencies of 7.1, 3.9, and 2.4 ms. It also reports typical idle power of 375–400 mW for the documented module context and warns about brief large current transients. Those models and conditions are not the project's 64×64 alpha=0.5 configuration. They nevertheless show why a blanket under-150 mW claim cannot be generalized to this module. [web:45]

Distinguish instantaneous active power, long-term duty-cycled average, incremental inference power, complete board power, and spacecraft power. A low average obtained by infrequent inference does not imply equally low active power.

## Proposed minimum hardware matrix

| Tier | Purpose | Record |
|---|---|---|
| Desktop reference CPU | Software correctness and baseline | CPU, ISA, OS, runtime, frequency policy |
| One exact Cortex-M board | Test MCU fit and timing | Part, SRAM banks, flash, clock, toolchain |
| One exact embedded Linux board | Test payload-like pipeline | CPU, RAM, storage, I/O, governor |
| Optional accelerator | Test graph placement tradeoffs | Product revision, compiler, runtime, host cost |

Begin with one intended target. A broad unmeasured device list is less informative than one reproducible end-to-end trace.

## Timing contract

Measure three boundaries:

1. Kernel/model invoke only, with tensors already prepared.
2. Tile pipeline, including normalization, quantization, invoke, dequantization or decision.
3. Scene pipeline, including acquisition/transfer, tiling, storage and packet preparation as applicable.

Use batch size one unless the mission actually batches. Declare thread count, affinity, CPU frequency, cache state, compiler flags, delegate settings, and thermal state. Separate cold start and warm steady state. The note reports 1,000 iterations after warm-up; that can estimate an average but does not establish tail timing or a hard deadline. [file:1]

Report median, mean, standard deviation, p95, p99, minimum, maximum, sample count, and deadline misses. Repeat under representative contention and temperature. A p99 result is not worst-case execution-time certification.

## Memory contract

Measure model binary and compiled artifact in bytes, nonvolatile placement, peak tensor arena or equivalent allocations, scratch buffers, stack high-water mark, heap peak, camera buffers, tile buffers, and other task allocations. Include double buffering if capture overlaps processing. Account for alignment and fragmentation or static allocator padding. Report memory by bank when DMA or accelerators impose placement constraints.

## Power and energy procedure

Use a suitable current/voltage measurement method at a declared rail, with bandwidth adequate for the question. Synchronize inference start/stop markers to the trace. Preserve raw samples and instrument calibration information. Avoid claiming transient peaks from a low-rate instrument that can measure only averages.

\[
E_{tile}=\int_{t_0}^{t_1}V(t)I(t)\,dt.
\]

Report total energy over the interval and, optionally, incremental energy relative to a measured idle baseline. Include host and I/O if making a board-level claim. Measure boot, model loading, and wake-up overhead separately if duty cycling is proposed.

## Flight-readiness ladder

Proposed stages: offline research prototype; on-target laboratory demonstration; hardware-in-the-loop payload integration; environmental and fault-injection testing; mission acceptance; monitored flight demonstration. A passing dataset benchmark establishes only part of the first stage.

Investigate thermal-vacuum behavior, radiation-related faults appropriate to the mission, supply transients, watchdog recovery, memory integrity, corrupted inputs, invalid metadata, and safe-mode operation under an approved engineering plan. Commercial operating-temperature or vibration specifications are not equivalent to spacecraft qualification.

ESA's PhiSat precedent motivates onboard cloud filtering and identifies Myriad 2 in that lineage. It does not qualify Myriad X or Coral by association. [web:20]

## Safe operational posture

Until system validation is complete, run triage in shadow mode and retain the original data. Log recommended discards and compare with ground assessment. Destructive deletion should require a mission-approved policy, integrity checks, a fallback path, and demonstrated acceptable false-discard risk.

---
Evidence convention: [file:1] denotes the supplied technical note. [web:N] denotes an externally retrieved source identified in document 15. “Reported” means claimed in the note, not independently reproduced. “Derived” means arithmetic or analysis of reported inputs. “Proposed” means a protocol, design, hypothesis, or illustrative assumption that has not been experimentally validated here. Prepared 17 November 2026.
