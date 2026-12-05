# CMOS 8:1 Multiplexer Using Transmission-Gate Logic

## Overview

This project presents the design and performance analysis of an 8-to-1 multiplexer using CMOS transmission-gate logic.

The multiplexer selects one of eight digital inputs based on three select signals and routes the selected input to a single output. The design uses a hierarchical three-stage tree architecture consisting of seven 2:1 multiplexers.

The circuit was designed and simulated using Cadence Virtuoso with a generic 90 nm CMOS technology (gpdk090).

## Objectives

- Design an 8:1 multiplexer using CMOS transmission-gate logic.
- Implement the circuit using cascaded 2:1 multiplexer stages.
- Understand the operation of NMOS and PMOS transmission gates.
- Analyze transient response and output selection.
- Evaluate propagation delay, average power consumption and power-delay product (PDP).
- Study the advantages and trade-offs of transmission-gate logic.

## Circuit Architecture

The design consists of:

- 8 data inputs: D0–D7
- 3 select inputs: S0, S1, S2
- 1 output: Y
- 7 transmission-gate-based 2:1 multiplexers
- 3 CMOS inverters to generate complementary select signals

The architecture uses three selection stages:

1. Stage 1: Four 2:1 multiplexers select between the eight input signals.
2. Stage 2: Two 2:1 multiplexers select between the intermediate outputs.
3. Stage 3: One 2:1 multiplexer generates the final output.

## Truth Tables and Functional Verification

### 1. Truth Table of a 2:1 Multiplexer

The 2:1 multiplexer is the fundamental building block of the proposed 8:1 multiplexer. Its output is determined by the select signal S.

| Select (S) | Input A | Input B | Output Y |
|:---:|:---:|:---:|:---:|
| 0 | 0 | X | 0 |
| 0 | 1 | X | 1 |
| 1 | X | 0 | 0 |
| 1 | X | 1 | 1 |

Boolean expression:

Y = S̅A + SB

Here, X represents a don't-care input.

### 2. Truth Table of an 8:1 Multiplexer

The 8:1 multiplexer uses three select signals (S2, S1 and S0) to select one of eight data inputs (D0–D7) and transfer it to the output Y.

| S2 | S1 | S0 | Selected Input as Output | Path through the tree |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | D0 | A0 → B0 → Y |
| 0 | 0 | 1 | D1 | A0 → B0 → Y |
| 0 | 1 | 0 | D2 | A1 → B0 → Y |
| 0 | 1 | 1 | D3 | A1 → B0 → Y |
| 1 | 0 | 0 | D4 | A2 → B1 → Y |
| 1 | 0 | 1 | D5 | A2 → B1 → Y |
| 1 | 1 | 0 | D6 | A3 → B1 → Y |
| 1 | 1 | 1 | D7 | A3 → B1 → Y |

### 3. Boolean Expression

The Boolean expression for the 8:1 multiplexer is:

Y = S̅2S̅1S̅0D0 + S̅2S̅1S0D1 + S̅2S1S̅0D2 + S̅2S1S0D3 + S2S̅1S̅0D4 + S2S̅1S0D5 + S2S1S̅0D6 + S2S1S0D7

### 4. Functional Verification

The circuit functionality is verified by applying different combinations of select signals and checking whether the corresponding data input appears at the output.

All eight possible select combinations, ranging from 000 to 111, are considered during transient simulation.

The simulated output is compared against the expected truth table to verify correct input selection.

**Total transistor count: 34**

- 28 transistors in 14 transmission gates.
- 6 transistors in 3 select-signal inverters.

## Technology and Tools

| Parameter | Specification |
|---|---|
| Design style | CMOS Transmission-Gate Logic |
| Technology | Generic 90 nm CMOS (gpdk090) |
| Supply voltage | 1 V |
| Design software | Cadence Virtuoso |
| Architecture | Three-stage 8:1 MUX tree |

## Working Principle

A CMOS transmission gate consists of an NMOS and PMOS transistor connected in parallel, controlled by complementary signals.

Unlike an NMOS-only or PMOS-only pass transistor, a transmission gate can pass both logic HIGH and logic LOW levels without the usual threshold-voltage degradation.

The three select signals determine which of the eight data inputs reaches the output.

## Simulation and Performance Analysis

The design was evaluated through circuit simulations, including:

- Transient response analysis.
- Verification of all eight input-selection states (000–111).
- Average power consumption analysis.
- Propagation delay evaluation.
- Power-delay product (PDP) analysis.

Simulation waveforms and numerical performance results will be included in the `simulations/` and `results/` directories.

## Key Design Characteristics

- Hierarchical implementation using seven 2:1 multiplexers.
- CMOS transmission-gate-based switching.
- Full rail-to-rail signal transfer.
- Reduced transistor count compared with a conventional NAND-based static CMOS implementation.
- Trade-offs between transistor sizing, propagation delay and dynamic power.

## Future Scope

- Transistor sizing optimization.
- Physical layout implementation.
- Design Rule Check (DRC) and Layout Versus Schematic (LVS) verification.
- PVT corner and Monte Carlo analysis.
- Comparative evaluation against other multiplexer logic styles.

## Authors

Sonali Kumari
Vellore Institute of Technology, Vellore

## Acknowledgements

This project was developed as part of VLSI design coursework and explores the application of CMOS transmission-gate logic in digital circuit design.
