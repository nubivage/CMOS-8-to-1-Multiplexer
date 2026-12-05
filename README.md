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
