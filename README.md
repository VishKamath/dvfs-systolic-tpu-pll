# DVFS-Enabled, Fault-Tolerant 4×4 Systolic Array TPU Tile with Integrated Charge-Pump PLL

![Status](https://img.shields.io/badge/Status-In%20Progress%20(Dec%202026%20--%20Apr%202027)-blue)
![Domain](https://img.shields.io/badge/Domain-Mixed--Signal%20%7C%20Low--Power%20RTL%20%7C%20DFT%20%7C%20TCAD-informational)
![Tools](https://img.shields.io/badge/EDA-Cadence%20Virtuoso%20%7C%20Genus%20%7C%20Synopsys%20Sentaurus-orange)

A full-flow mixed-signal System-on-Chip (SoC) subsystem pairing a **4×4 INT8 Systolic Array Tensor Processing Unit (TPU) tile** with an on-chip **1 GHz Charge-Pump Phase-Locked Loop (CP-PLL)** for Dynamic Voltage and Frequency Scaling (DVFS). Built from device-level TCAD modeling and custom analog layout up through UPF-driven low-power synthesis and Design-for-Test (DFT) insertion.

---

## System Architecture

```text
                       +---------------------------------------------------+
                       |            ANALOG / MIXED-SIGNAL DOMAIN           |
  Ref Clock (50 MHz) ->|  [ PFD ] -> [ Cascode Charge Pump ] -> [ Loop     |
                       |                                          Filter ] |
                       |                                             |     |
  Droop Trigger <------|  [ Bandgap Supply Droop Comparator ]        v     |
       |               |                                     [ Diff. VCO ] |
       |               +---------------------------------------------|-----+
       |                                                             | (200 MHz - 1.0 GHz)
       v                                                             v
+----------------------------------------------------------------------------------+
|                       DIGITAL COMPUTE & DFT DOMAIN (0.8 V Core)                  |
|                                                                                  |
|  [ DVFS & Power Controller (UPF) ] ---> Clock Gating / Power Gating / Level Shift|
|                                                                                  |
|  +-----------------------+     +----------------------------------------------+  |
|  |  Weight/Act SRAM      |     |         4x4 INT8 Systolic Array Tile         |  |
|  |  + March C- MBIST     | --> |  [ PE00 ] -> [ PE01 ] -> [ PE02 ] -> [ PE03 ]|  |
|  |  + BISR Spare Rows    |     |  (Zero-Skipping Data Gating + Approx. MACs)  |  |
|  +-----------------------+     +----------------------------------------------+  |
|                                                        |                         |
|  +----------------------------------------------------------------------------+  |
|  |  DFT Wrapper: Broadcast Scan Compression | LFSR/MISR L-BIST | TDC Jitter   |  |
|  +----------------------------------------------------------------------------+  |
+----------------------------------------------------------------------------------+
```

---

## Key Technical Features

### 1. Analog & Mixed-Signal Clocking (`analog/`)
* **Charge-Pump PLL (CP-PLL):** Phase-Frequency Detector (PFD), Cascode Current-Mirror Charge Pump, 2nd-Order Passive Loop Filter, and Differential Current-Starved Ring VCO supporting dynamic frequency switching between **200 MHz** (low-power/idle) and **1.0 GHz** (peak AI inference).
* **Supply Droop Monitor:** Bandgap-referenced comparator monitoring the TPU core rail to detect high-$di/dt$ switching droops and trigger automated PLL frequency down-scaling.
* **Custom Layout & PEX:** Common-centroid matching for differential VCO and current mirror stages in Cadence Virtuoso, verified with post-layout parasitic extraction (PEX).

### 2. Low-Power Architecture & UPF Flow (`rtl/` & `low_power/`)
* **Zero-Skipping Data Gating:** Suppresses multiplier switching when input activations or weights evaluate to zero, targeting sparse neural network workloads.
* **Approximate Arithmetic:** Implements Lower-Part-OR / Approximate Mirror Adders (LOA/AMA) in the LSBs of PE accumulators to reduce dynamic power and area.
* **Multi-Supply Voltage (MSV) & UPF:** Partitions the **0.8 V** systolic array core from the **1.2 V / 1.8 V** PLL/I/O domain using level shifters, coarse-grain header/footer sleep transistors, isolation cells, and Unified Power Format (`.upf`) power-intent scripts.

### 3. Design-for-Test & On-Chip Diagnostics (`dft/`)
* **Broadcast Scan Compression:** Exploits the structural regularity of systolic PE columns to broadcast shared test stimuli alongside a space compactor, cutting test data volume and test application time.
* **Logic & Memory BIST:** Integrates an LFSR/MISR **L-BIST** engine for PE control logic and a **March C- / MATS+ MBIST** controller with **Built-In Self-Repair (BISR)** spare rows for the local SRAM weight buffer.
* **On-Chip Jitter BIST:** All-digital Time-to-Digital Converter (TDC) to measure PLL lock status and period jitter without high-speed external probes.

### 4. TCAD Process & Corner Characterization (`tcad/`)
* **Device & Interconnect Modeling:** Synopsys Sentaurus simulation of gate oxide growth, shallow source/drain ion implantation, silicide contacts, and multi-level Cu/low-$\kappa$ interconnect parasitics.
* **Corner Sign-Off:** Extraction of FF, SS, and TT process corners to quantify $V_{th}$ mismatch in the VCO and worst-case RC interconnect delay across the systolic clock tree.

---

## Performance & Verification Metrics

| Metric / Parameter | Target | Achieved | Verification Flow |
| :--- | :--- | :--- | :--- |
| **PLL Frequency Tuning Range** | 200 MHz – 1.0 GHz | *TBD (Jan 2027)* | Virtuoso Spectre / PEX |
| **PLL Lock Time & RMS Jitter** | < 1.5 µs / < 5 ps | *TBD (Jan 2027)* | Transient Noise & TDC BIST |
| **Peak Systolic Throughput (4×4 INT8)** | 32 GOPS @ 1 GHz | *TBD (Dec 2026)* | SystemVerilog Testbench |
| **Dynamic Power Savings (Zero-Skip + Approx.)** | > 40% (50% sparsity) | *TBD (Jan 2027)* | Genus / PrimeTime PX |
| **Standby Leakage Reduction (UPF Power Gating)** | > 65% | *TBD (Feb 2027)* | UPF Power-Aware Sim |
| **Stuck-At & Transition Fault Coverage** | > 96% | *TBD (Feb 2027)* | ATPG / Fault Simulation |
| **Scan Compression Ratio** | 4× | *TBD (Feb 2027)* | DFT Synthesis |

---

## Repository Structure

```text
dvfs-systolic-tpu-pll/
├── docs/                  # Architecture diagrams, block specs, and final technical report
├── rtl/                   # SystemVerilog source for 4x4 PE array, zero-skipping MAC, & DVFS FSM
├── tb/                    # Self-checking testbenches and sparse matrix stimulus vectors
├── analog/                # Virtuoso schematics, testbenches, and layout notes for CP-PLL & comparator
├── low_power/             # UPF (.upf) power intent files, synthesis scripts, and power reports
├── dft/                   # Scan insertion scripts, L-BIST/MBIST RTL, TDC monitor, & coverage logs
└── tcad/                  # Sentaurus process/device scripts and extracted corner SPICE models
```

---

## Roadmap & Milestones
- [x] System architecture definition and block-level interface specification
- [ ] **Phase 1 (Dec 2026):** 4×4 INT8 Systolic Array RTL with zero-skipping data gating & approximate MACs
- [ ] **Phase 2 (Jan 2027):** Charge-Pump PLL & supply droop comparator schematic, lock verification, and custom layout
- [ ] **Phase 3 (Feb 2027):** UPF multi-supply integration, scan compression, L-BIST/MBIST, and fault simulation
- [ ] **Phase 4 (Mar 2027):** Sentaurus TCAD process corner extraction and mixed-signal AMS co-simulation
