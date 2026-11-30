# YuanGrid / YuanLinear

[简体中文](README.md) | English

<p align="center">
  <img src="docs/logo/YuanLinear.png" alt="YuanLinear" width="880">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/FPGA-RFSOC%20GEN3-612B9B?style=flat-square&labelColor=B48B2E" alt="FPGA RFSoC Gen3">
  <img src="https://img.shields.io/badge/BAND-1.5--2%20GHz-612B9B?style=flat-square&labelColor=B48B2E" alt="BAND 1.5-2 GHz">
  <img src="https://img.shields.io/badge/SAMPLE-4%20GSPS-612B9B?style=flat-square&labelColor=B48B2E" alt="SAMPLE 4 GSPS">
  <img src="https://img.shields.io/badge/PA-16%20to%20256%20CH-612B9B?style=flat-square&labelColor=B48B2E" alt="PA 16 to 256 CH">
  <img src="https://img.shields.io/badge/LOOP-SAMPLE%20EXACT-612B9B?style=flat-square&labelColor=B48B2E" alt="LOOP SAMPLE EXACT">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LATENCY-CONSTANT%20%3C300ns-612B9B?style=flat-square&labelColor=B48B2E" alt="LATENCY CONSTANT <300ns">
  <img src="https://img.shields.io/badge/QUANT-INT8%20%7C%20INT4-612B9B?style=flat-square&labelColor=B48B2E" alt="QUANT INT8 | INT4">
  <img src="https://img.shields.io/badge/PARITY-BIT--EXACT%20L1--L5-612B9B?style=flat-square&labelColor=B48B2E" alt="PARITY BIT-EXACT L1-L5">
  <img src="https://img.shields.io/badge/ACLR-%E2%89%A58dB%20GAIN-612B9B?style=flat-square&labelColor=B48B2E" alt="ACLR >=8dB GAIN">
  <img src="https://img.shields.io/badge/NMSE-%E2%89%A4--40dB-612B9B?style=flat-square&labelColor=B48B2E" alt="NMSE <=-40dB">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PYTORCH-2.x-612B9B?style=flat-square&labelColor=B48B2E" alt="PYTORCH 2.x">
  <img src="https://img.shields.io/badge/QUANT-BREVITAS-612B9B?style=flat-square&labelColor=B48B2E" alt="QUANT Brevitas">
  <img src="https://img.shields.io/badge/HLS-HLS4ML-612B9B?style=flat-square&labelColor=B48B2E" alt="HLS hls4ml">
  <img src="https://img.shields.io/badge/TOOLCHAIN-VITIS%202023.2-612B9B?style=flat-square&labelColor=B48B2E" alt="TOOLCHAIN Vitis 2023.2">
  <img src="https://img.shields.io/badge/RUNTIME-PYNQ%203.x-612B9B?style=flat-square&labelColor=B48B2E" alt="RUNTIME PYNQ 3.x">
  <img src="https://img.shields.io/badge/SDR-ADRV9009-612B9B?style=flat-square&labelColor=B48B2E" alt="SDR ADRV9009">
  <img src="https://img.shields.io/badge/SISTER-YuanEdge-612B9B?style=flat-square&labelColor=B48B2E" alt="SISTER YuanEdge">
</p>

YuanLinear is an open-source project from [YuanGrid](http://www.yuangrid.com) aimed at wideband 6G front-ends. It puts a neural network **inside the power amplifier's linearisation loop**, so that predistortion runs per sample, per antenna path, within the sample budget — rather than leaving the network in baseband doing post-processing.

Commercial predistortion today uses memory polynomials or Volterra series: a fixed structure with parameter identification. That works well at 5G's 100–400 MHz bandwidth. Once 6G pushes instantaneous bandwidth to 1–10 GHz and channel counts from 64 to 256 and beyond, it hits two walls: the number of Volterra kernels grows polynomially with bandwidth, so model complexity runs away; and thermal effects couple more tightly with memory effects in the device nonlinearity, so a fixed basis fails to fit. **This is not for lack of effort — the existing methods simply cannot reach that regime.** That gap is where a neural network belongs: far fewer parameters to approximate a far more complex nonlinearity.

One thing needs saying plainly: the bottleneck on this path was never "not enough compute." It is **determinism**. Every sample period must complete one forward pass; drop a single sample and the spectrum is corrupted. A GPU can do the multiplications, but it cannot guarantee worst-case completion time — and in this setting, worst case is the only metric anyone cares about. YuanLinear puts that path into synthesizable hardware where it can be counted cycle by cycle, then measures the latency, jitter and spectral improvement of every stage.

The project shares its methodology with the sister project [YuanEdge](https://github.com/YuanGrid/YuanEdge), applied at two extremes: YuanEdge squeezes neural inference into the millisecond budget from exposure to torque; YuanLinear squeezes it into the nanosecond budget from sample to transmit. Both reuse the same fully streaming HLS dataflow, the same Brevitas low-bit quantisation, and the same five-level bit-exact verification.

> This repository is the open-source YuanLinear project, releasing RTL, drivers and tooling under Apache-2.0.

**The project is at v0.1, design phase.** The technical route and verification methodology are settled; no code has landed. Everything below describes committed design goals and acceptance metrics, not shipped features. Every metric states how it will be measured — if you think one is unachievable, open an issue.

## Contents

- [1 Project status](#1-project-status)
- [2 Design trade-off](#2-design-trade-off-why-the-network-must-live-inside-the-rf-loop)
- [3 Architecture](#3-architecture)
  - [3.1 Data path](#31-data-path)
  - [3.2 Why FPGA and not GPU](#32-why-fpga-and-not-gpu)
  - [3.3 Four hard constraints](#33-four-hard-constraints)
- [4 Latency and throughput budget](#4-latency-and-throughput-budget)
- [5 Verification](#5-verification-bit-exact-parity--rf-metrics)
- [6 Hardware packages](#6-hardware-packages)
- [7 Implementation path](#7-implementation-path)
- [8 Roadmap](#8-roadmap)
- [9 Repository layout](#9-repository-layout)
- [10 Getting started](#10-getting-started)
- [11 Contributing](#11-contributing)
- [12 License](#12-license)

## 1 Project status

**v0.1 · design phase.** The technical route and verification methodology are settled; no code has landed yet.

What this repository offers today is a **falsifiable design**: a metric table that states its own measurement method and acceptance threshold. Its value is that anyone can challenge those numbers — how the latency budget was derived, why an 8 dB ACLR gain is achievable, under which stimuli bit-exact parity holds. Publishing at the design stage is precisely so those challenges arrive before the code does.

## 2 Design trade-off: why the network must live inside the RF loop

Start with the approach that keeps the network *outside* the loop, and why it falls short.

If the network sits in baseband, processing an already-digitised signal, it only ever sees the ideal waveform — before the power amplifier has dirtied it. It cannot learn the amplifier's actual AM/AM, AM/PM and memory effects; it learns a statistical approximation. That is barely adequate at narrow bandwidth with a stable device. Widen the band or shift the temperature, and the model instantly mismatches.

Real predistortion has to close the loop: sample the transmit signal → couple it back → downconvert and capture → align against the ideal → update the model → apply it to the next transmission. **The network lives inside the path, not beside it.**

That distinction defines the nature of the whole project: it is not a machine-learning problem, it is a **real-time correctness problem**.

## 3 Architecture

### 3.1 Data path

```
                ┌──────────── non-real-time (CPU / GPU) ────────────┐
                │  coefficient training · thermal tracking ·        │
                │  quantisation rescaling                           │
                │  rate 10 Hz – 1 kHz, slow is fine                 │
                └───────────────┬───────────────────────────────────┘
                                │ AXI-Lite coefficient load
                                ▼
  baseband ──► ┌──────────────────────────────────┐
               │  real-time domain (PL)            │
               │  per-path independent coefficients│
               │                                   │
               │  DPD NN ──► interp/upsample ──► RF-DAC │──► PA ──► antenna
               │      ▲                            │      │
               │      │                            │      │
               │  delay align ◄── decimate ── RF-ADC ◄──────┘
               │                                   │   directional coupler
               │  fully streaming · zero DRAM · fixed cycles │
               └──────────────────────────────────┘
```

The real-time domain does one thing: take every incoming sample, run the forward pass with the current coefficients, send it out. Coefficient updates run on a side path — slow, and never blocking.

### 3.2 Why FPGA and not GPU

Three constraints that neither software nor a GPU can meet:

**One: no sample may be dropped.** 4 GSPS per path means a new sample every 250 ps; 256 paths means 256 samples every 250 ps. GPU scheduling granularity is microseconds — a single context switch costs thousands of samples.

**Two: worst case, not average.** A GPU's average throughput is ample, but DPD only cares about worst-case completion time. One overrun is one spectral spur, and spectral masks are defined by worst case.

**Three: 256 paths each running its own model.** Every amplifier has different AM/AM, AM/PM and memory effects, so coefficients cannot be shared. That is 256 independent real-time tasks with identical deadlines — precisely the FPGA's shape, not the GPU's.

### 3.3 Four hard constraints

Determinism is not something you tune for. It is guaranteed by these four constraints:

1. **Weights and intermediate activations stay on-chip** (BRAM / URAM). Zero DRAM round-trips on the forward path.
2. **Fully streaming** (`AXI-Stream` + `#pragma HLS DATAFLOW`), never layer-by-layer register writes.
3. **Fixed network structure** — layer counts, node counts and iteration counts are hard-coded; no dynamic pruning, no early exit. Only a fixed structure has fixed latency.
4. **The real-time domain never touches an operating system.** Linux on the PS configures, monitors and performs slow coefficient updates; once running, the forward path is driven by PL hardware state machines.

## 4 Latency and throughput budget

Targets, 4 GSPS per path at 1.5–2 GHz instantaneous bandwidth, 16 paths in phase two:

| Stage | Hosted by | Target | Note |
|---|---|---|---|
| Forward predistortion (per sample) | PL | ≤ 300 ns, **zero-sample jitter** | Fully streaming pipeline, constant depth |
| Feedback capture and alignment | PL | ±1 sample | Gain and phase normalised |
| Coefficient update (thermal tracking) | PS / GPU | 10 Hz – 1 kHz | Not real-time; slow is acceptable |
| Per-path sample rate | RF-DAC | 4 GSPS | Gen3 RFSoC |
| Instantaneous bandwidth | — | ≈1.5–2 GHz | 8 GHz in phase five |
| Parallel paths | PL | 16 → 256 | Independent coefficients per path |

Throughput budget — this is the central engineering tension of the project:

| Item | Value |
|---|---|
| MACs per sample (int8) | 24 – 48 |
| Single path, 4 GSPS × 32 MAC | 128 GMAC/s |
| 16-path aggregate | ≈2 TMAC/s ≈ 4 TOPS |
| Weights per path | < 4 KB; 16 paths < 64 KB (all on-chip) |
| Requirement | All on-chip, with constant latency |

4 TOPS is tight for a ZU4xDR — which is exactly the technical difficulty here, and exactly why low-bit quantisation and pipeline design must be pushed to their limit. **The challenge is not fitting the model in; it is fitting it in while keeping latency constant.**

## 5 Verification: bit-exact parity + RF metrics

The first half is numerical, reusing the five-level progressive comparison from [YuanEdge](https://github.com/YuanGrid/YuanEdge), all enforced in CI:

| Level | Reference | Criterion |
|---|---|---|
| L1 | PyTorch fp32 golden model | Baseline; fixed seeds plus slices of real captured data |
| L2 | Brevitas quantised model (CPU sim) | Point-by-point time-domain match, NMSE ≤ −40 dB |
| L3 | HLS C simulation (`csim`) | **Bit-identical** to L2 |
| L4 | RTL co-simulation (`cosim`) | **Bit-identical** to L3 |
| L5 | FPGA hardware | **Bit-identical** to L4, on the same stimulus vectors |

The second half is RF verification, and this half cannot be done in software at all:

| Metric | Instrument | Target |
|---|---|---|
| ACLR | Spectrum analyser, per 3GPP bandwidth configuration | ≥ 8 dB improvement over the no-DPD baseline |
| EVM | Vector signal analyser, standard constellation | Meets the requirement for the modulation order |
| NMSE | Offline comparison on captured data | ≤ −40 dB |
| Out-of-band emission | Spectral mask comparison | Inside the mask |
| Thermal drift | Temperature chamber, −20 °C to +60 °C | Back within ±1 dB of baseline after coefficient update |

That last row is the project's central argument: **simulation can only predict room temperature, a single unit, a typical device.** ACLR, EVM and thermal drift all require the signal to physically pass through the amplifier — which is precisely why this path cannot be validated in software.

## 6 Hardware packages

To make learning and experimentation easier, [YuanGrid](http://www.yuangrid.com) provides two curated hardware packages. The full itemised list is in **[docs/HARDWARE.md](docs/HARDWARE.md)** (Chinese).

| Package | Contents | Intended use |
|---|---|---|
| **YuanLinear-HWPKG-R** | Required set | Narrowband start: verify on real devices whether neural predistortion converges |
| **YuanLinear-HWPKG-RO** | Required + optional set | Wideband and multi-path: push to GHz-class bandwidth and parallel channels |

The two differ only in the expansion items. **The required package already covers the acceptance criteria for phases one and two**; the optional package targets multi-path and wideband verification from phase three onward.

### 6.1 YuanLinear-HWPKG-R · required package

| Group | Key items |
|---|---|
| RF transceiver | ADRV9009-class wideband evaluation board (75 MHz–6 GHz, supports several hundred MHz instantaneous bandwidth) |
| Power amplification | Driver amplifier + PA module + thermal hardware |
| Feedback path | Directional coupler / circulator, stepped attenuator bank, limiter protection |
| Measurement | Spectrum analyser (ACLR-capable), vector signal generator |
| Connectivity | 50 Ω loads, fixed attenuators, RF cables and adapters |
| Power | Multi-rail DC supply |

### 6.2 YuanLinear-HWPKG-RO · required + optional package

Everything in the required package, plus:

| Expansion item | Group | What it solves |
|---|---|---|
| RFSoC Gen3 board | Compute | Pushes bandwidth to GHz class and channel count to multiple paths — the project's real target regime |
| Wideband vector signal analyser | Measurement | Analysis bandwidth must exceed the signal bandwidth; a narrowband VSA cannot measure EVM at GHz-class bandwidth |
| Multi-channel phase-coherence fixture | Measurement | Multi-path experiments need an amplitude/phase reference, or the error leaks into the model |
| High-bandwidth sampling oscilloscope | Measurement | Observes time-domain detail and feedback alignment error |
| Temperature chamber | Environment | Thermal drift is the core argument of this direction — without a chamber, that curve cannot be produced |

## 7 Implementation path

Three tiers, weighted **2 : 6 : 2**:

| Tier | Toolchain | Role |
|---|---|---|
| A | Plain PyTorch + offline data | **Baseline only**: reproduce polynomial DPD and confirm the evaluation method is trustworthy |
| **B** | **Vitis HLS + Brevitas + hls4ml** | **Primary.** Fully streaming dataflow, compile-time constant latency |
| C | Hand-written RTL for the forward path | Only for critical operators; everything else stays in HLS |

The reasoning matches YuanEdge: hls4ml supports low-bit quantisation, streaming dataflow yields constant latency by construction, and the `latency` figure Vitis HLS reports converts directly to nanoseconds — a metric you can put in a document.

**Model shapes that map well to the FPGA**:

1. Small fully connected networks (1–2 hidden layers, 16–64 nodes each), 24–48 MACs per sample
2. Short-memory 1-D convolution (to capture memory effects, kernel length ≤ 8)
3. ❌ large attention blocks ❌ per-sample recurrent networks ❌ anything needing dynamic control flow

## 8 Roadmap

| Milestone | Weeks | Deliverable | Acceptance |
|---|---|---|---|
| **M0** Baseline & measurement | 1–3 | PA model library, measurement framework, polynomial DPD baseline | ACLR / EVM / NMSE all reproducible |
| **M1** Neural predistortion on real devices | 4–10 | Single path, hundreds of MHz, offline training + online inference | ≥ 3 dB over the polynomial baseline, generalising to unseen data segments |
| **M2** Fully streaming HLS engine | 11–20 | Single path at 4 GSPS, constant-latency forward path | latency ≤ 300 ns with zero-sample jitter; five-level parity passes |
| **M3** Multi-path parallelism | 21–32 | 16 paths, independent coefficients per path | Aggregate throughput met; ACLR gain consistent across paths |
| **M4** Thermal and device drift | 33–44 | Temperature-chamber experiments + adaptive coefficient update | ACLR within ±1 dB from −20 °C to +60 °C |
| **M5** Wideband and scale | 45+ | 8 GHz-class instantaneous bandwidth, 256 paths | Inside candidate 6G spectral masks |

## 9 Repository layout

A complete project, from the RF chain through to measurement and acceptance. Every directory exists and carries its own README; code lands milestone by milestone.

```
YuanLinear/
├─ rf/                  RF chain: couplers, attenuation, feedback path, link budget
├─ dpd/                 Model definitions, training, quantisation, datasets
├─ fpga/
│  ├─ hls/              Streaming predistortion engine (hls4ml output + hand-written layers)
│  ├─ rtl/              Top level, time alignment, coefficient fanout, multi-path scheduling
│  ├─ constr/           Timing constraints and multi-cycle paths
│  └─ bd/               Vivado block design + one-shot Tcl rebuild
├─ sw/
│  ├─ pynq/             Board drivers, DMA, register maps
│  └─ tools/            Coefficient delivery, thermal tracking, calibration scripts
├─ bench/
│  ├─ numeric/          Five-level bit-exact comparison, enforced in CI
│  ├─ rf/               ACLR / EVM / NMSE measurement and report generation
│  └─ report/           Generated metric cards
└─ docs/
   ├─ HARDWARE.md       Hardware packages (HWPKG-R / HWPKG-RO)
   └─ logo/             Brand assets
```

## 10 Getting started

⚠️ **There is no runnable code yet.** The workflow below is the target; it becomes usable progressively after M1.

```bash
git clone https://github.com/YuanGrid/YuanLinear.git
cd YuanLinear
```

Planned dependencies: Python 3.10 · PyTorch · Brevitas · ONNX · hls4ml · Vitis HLS / Vivado 2023.2+ · PYNQ 3.x · scikit-rf · NumPy/SciPy

> The toolchain will be **pinned to 2023.2** and containerized. Vitis/Vivado version hell is the most common way projects like this die.

## 11 Contributing

YuanLinear is developed in the open and meant to grow as a shared effort. The project is early, which makes this the best time to join:

- Challenge any metric above in [Issues](https://github.com/YuanGrid/YuanLinear/issues)
- If you have RFSoC / hls4ml / PA modelling experience, claim the M1 data capture and baseline
- If you've built deterministic inference on other platforms, bring your measurement methodology over

Organisations and individuals interested in collaborating are welcome to reach us at hfli@yuangrid.com or by phone / WeChat +86 18362630238.

## 12 License

[Apache-2.0](LICENSE). Hardware design files will be released separately under CERN-OHL-S-2.0.

## References

- [hls4ml](https://github.com/fastmachinelearning/hls4ml) — fully streaming PyTorch/ONNX to FPGA compilation
- [Brevitas](https://github.com/Xilinx/brevitas) — quantization-aware training
- [YuanEdge](https://github.com/YuanGrid/YuanEdge) — sister project applying the same methodology to deterministic edge inference
- [AMD Versal RF Series](https://www.amd.com/en/products/adaptive-socs-and-fpgas/versal/rf-series.html) — next-generation platform with integrated 18 GHz RF-ADC/DAC
- 3GPP TS 38.141 / TS 38.104 — base station RF metrics and spectral masks (the basis for ACLR and EVM criteria)
