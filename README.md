# Eye-Opening Arbiter PUF in 65 nm CMOS

A transistor-level implementation of an **Eye-Opening Arbiter Physically Unclonable Function (PUF)** in a **65 nm CMOS** process.
The design follows the hybrid RO–Arbiter architecture of Driemeyer et al. (IEEE JSSC, 2026). Two ring oscillators race each other, and the race is resolved by an arbiter over a short, bounded window, with dead-zone masking and Auto-Error (AE) detection.

Designed in **Cadence Virtuoso** and verified in **Spectre** through Monte Carlo campaigns across temperature and supply corners.

The circuit details, design methodology, simulation setup and complete results are in the report in [`reports/`](reports/). The report also surveys SRAM and RO PUF architectures that motivate this design.

## At a glance

| Parameter | Value |
|---|---|
| Technology | 65 nm CMOS |
| Evaluation window, T_EN | 10 ns |
| Dead-zone, DZ | 113 ps (8-stage imbalanced delay buffer) |
| Nominal RO frequency | ≈ 3.03 GHz |
| Monte Carlo | 1000 instances (plus a 250-instance repeatability run) |
| BER after masking + AE detection | **1.55 – 1.76 %** (raw: 10.4 – 16.5 %) |
| Uniformity | **52.4 – 52.6 %** |
| Uniqueness | **49.9 %** |
| Enrollment yield (masking) | 47.2 % |

## Ongoing work

- Another hybrid version of this architecture had been devised and designed, with **yield improvement of about 2.5x**. Further analysis is in the way.
- Adding a **secondary RO chain** as a fallback for masked pairs, to improve enrollment yield.

## Architecture

**Ring oscillators:** two nominally identical ring oscillators, enabled through a NAND first stage and sized for closely matched frequencies while keeping enough process-induced delay variation.

**Phase comparison:** the design measures the accumulated phase difference between the two oscillators over a short window, instead of counting absolute frequency over a long one.

**Dead-zone:** a hard-coded imbalanced delay buffer (DZ = 113 ps). A bit is latched only once the accumulated phase difference exceeds DZ, and that sets the minimum resolvable frequency difference.

**Arbiter:** dynamic **TSPC D flip-flops**, with **auto-latch** circuitry that protects the dynamic nodes after the decision.

**Oscillation termination:** XOR-based logic stops both oscillators once the race resolves.

**Masking and AE detection:**
- Masking enrolls only responses with a valid arbitration outcome.
- AE detection flags unresolved or metastable arbitration events and discards them.

## Verification

- **Monte Carlo:** N = 1000 process-variation instances, each treated as an independent device. An independent N = 250 run checks repeatability.
- **Operating conditions:**
  - Normal: 20 °C, 1.0 V
  - Hot: 125 °C, 1.1 V
  - Cold: −40 °C, 0.9 V
- **BER comparisons:** Normal vs Hot, Normal vs Cold, and the combined Three-Corner case.
- **Four response tiers:** Raw, AE detection only, Masking only, and Masking + AE detection.

## Results (N = 1000)

**Bit error rate by mitigation tier**

| Tier | Normal vs Hot | Normal vs Cold | Three-Corner |
|---|---|---|---|
| Raw | 10.40 % | 11.00 % | 16.50 % |
| AE detection only | 15.67 % | 16.16 % | 9.40 % |
| Masking only | 3.60 % | 2.33 % | 4.03 % |
| **Masking + AE** | **1.76 %** | **1.71 %** | **1.55 %** |

Combining masking with AE detection gives a **6–10× BER reduction** over the raw response. AE detection alone does not help consistently, so the two mechanisms have to be used together.

**Response statistics after masking + AE detection**

| Corner | Accepted | 0s / 1s | Uniformity | Uniqueness |
|---|---|---|---|---|
| Normal vs Hot | 454 | 216 / 238 | 52.42 % | 49.88 % |
| Normal vs Cold | 468 | 222 / 246 | 52.56 % | 49.87 % |
| Three-Corner | 451 | 214 / 237 | 52.55 % | 49.87 % |

The N = 250 run reproduces these results: 46.8 % yield (vs 47.2 %), and 49.49 % uniformity with 49.99 % uniqueness on the Three-Corner case.

## Repository contents

```
reports/
└── EOA_Report.pdf   Architecture study, 65 nm implementation, Monte Carlo methodology and results
```

## Tools

Cadence Virtuoso (schematic entry), Spectre (transient and Monte Carlo simulation), plus post-processing scripts for BER, uniformity and uniqueness.

## Reference

B. Driemeyer, H. Mandry, D.-P. Wiens, J. G. Kauffman, J. Becker and M. Ortmanns, "An Eye-Opening Arbiter PUF With Auto-Error Detection and PVT-Robust Masking Achieving a BER of 2 × 10⁻⁸," *IEEE Journal of Solid-State Circuits*, vol. 61, no. 1, Jan. 2026.

## Author

**Jai Srikar Medarametla**, B.Tech ECE, IIIT Hyderabad, at iC-Wibes under Prof. Abhishek Srivastava
