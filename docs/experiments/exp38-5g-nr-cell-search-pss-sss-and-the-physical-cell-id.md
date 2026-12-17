# Experiment 38: 5G NR Cell Search: PSS, SSS and the Physical Cell ID

!!! info "From the book"
    Part XII, 5G NR. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To build the 5G NR downlink of [Experiment 37](exp37-5g-nr-resource-grid-ssb-data-and-control-channels.md) in YESDR Studio with the standard PSS and SSS, send it from the Deep Radio<sup>®</sup> Transmitter, and find its physical cell ID, timing and frequency offset with the Deep Radio<sup>®</sup> Receiver, as a phone does first.

## Overview

[Experiment 37](exp37-5g-nr-resource-grid-ssb-data-and-control-channels.md) built a 5G NR downlink in a separate program and only looked at it. This experiment builds the same downlink inside YESDR Studio, sends it from the Deep Radio<sup>®</sup> Transmitter, and receives it with the Deep Radio<sup>®</sup> Receiver that does what a phone does first: it finds the **synchronisation signals** and reads the **physical cell ID** (PCI) from them. Three flowgraphs do this (Figure 38.1). `NR_DL_TX.grc` has the controls of the generator window of [Experiment 37](exp37-5g-nr-resource-grid-ssb-data-and-control-channels.md) and sends the frame again and again. `NR_CELLSEARCH_RX.grc` is the cell search. `NR_DL_SIM.grc` joins the two without radios. The flowgraphs do not use pyPhyNR: the NR code (resource grid, OFDM, PSS, SSS, cell search) is inside their two Embedded Python Blocks.

![The three flowgraphs of this experiment](images/exp38-fig1.webp)

*Figure 38.1: The three flowgraphs of this experiment*

## What you will learn

-   How the NR PSS and SSS are built (3GPP TS 38.211) and how they give the physical cell ID

-   Where the SS/PBCH block sits in the carrier, and where to tune the receiver

-   How a receiver finds the PSS when it does not know the frequency offset, and reads the SSS

-   Why a transmitter must keep time, and how to tell when it does not

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver, joined by a cable with 30–40 dB of attenuation. **Software:** YESDR Studio with `NR_DL_TX.grc`, `NR_CELLSEARCH_RX.grc` and `NR_DL_SIM.grc`.

## The flowgraphs

**The three flowgraphs of this experiment**

| **Flowgraph**                          | **Controls**                                                                                                                                                                                                                                | **What it does and shows**                                                                                                                                                                                                                                                                                                              |
|:---------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| NR_DL_TX (Deep Radio<sup>®</sup> Transmitter)      | carrier frequency, TX gain, Transmit; numerology; bandwidth (5, 10, 15 MHz or the 20-RB SSB test carrier); PCI 0–1007; TDD slot pattern; SSB, PDCCH and PDSCH on/off, slots and power; PDSCH RBs and modulation; DMRS; TX sample rate; Save | The 5G NR Downlink Generator builds the 10 ms frame and sends it through `deep_radio_sink`. Spectrum, waterfall, \|*x*\| over one frame, a window with the resource grid, and a status line: carrier, Equation (37.3), PCI, the SSB offset of Equation (38.4), and whether the PC keeps up with the radio.                              |
| NR_CELLSEARCH_RX (Deep Radio<sup>®</sup> Receiver) | carrier frequency (as the TX), RX gain, numerology and bandwidth of the cell, coarse frequency correction, PSS detection, Record 1 s                                                                                                        | Deep Radio<sup>®</sup> Receiver at 1.92 MS/s tuned to *f*~SSB~. CELL ID box, PCI of each SSB, a status line (PSS, SSS, frequency offset, SS-RSRP, SNR, warnings), the equalised PSS and SSS, the SSS correlation over 336 values, spectrum, waterfall and the Physical Cell ID window (Figure 38.4). The record button saves 1 s of IQ to `IQoutput/rx_*.fc32`. |
| NR_DL_SIM (no radios)                  | the TX controls, frequency offset, noise amplitude, PSS detection                                                                                                                                                                           | The generator, moved to the SSB centre and to 1.92 MS/s, with offset and noise, into the cell search.                                                                                                                                                                                                                                   |

**TX sample rate.** The generator sends at 15.36 MS/s (FFT 1024 at 15 kHz, 512 at 30 kHz), which holds every carrier of Table 37.1 up to 15 MHz. This is a lot of samples for a PC to make and pass to the radio. Two lighter choices exist: 7.68 MS/s, the rate of Equation (37.3) for μ = 0 at 5 MHz (FFT 512), and 3.84 MS/s for the **SSB test carrier**, 20 RB at 15 kHz (3.6 MHz, FFT 256): just the SSB and what fits beside it. The test carrier is not a 3GPP channel bandwidth, but it holds everything a cell search needs. The generator measures how fast the radio really takes samples; if it is less than the chosen rate, its status line begins ‘TOO SLOW’. Change the rate only with the flowgraph stopped.

## Procedure

1.  **Simulation first.** Open `NR_DL_SIM.grc` and run it. Within a second the CELL ID box and the Physical Cell ID window show PCI 1. Change the Physical Cell ID (say to 777), then the numerology and the bandwidth, and watch the cell search follow. Raise the noise until the PCI is lost and note the SS-RSRP and SNR at that point.

2.  **Connect the radios by cable.** Connect the Deep Radio<sup>®</sup> Transmitter to the Deep Radio<sup>®</sup> Receiver through 30–40 dB of attenuation. A 3.6–15 MHz wide NR signal does not fit in the 865–867 MHz licence-free band, so do not transmit it over the air unless you are authorised to use the frequency.

3.  Open `NR_DL_TX.grc`. Before running it, set **TX sample rate** to 3.84 MS/s; then run it and set **Numerology** to μ = 0, **Bandwidth** to the SSB test carrier, the carrier to 866 MHz and the TX gain to about 50. Check that the status line says the radio ‘keeps up’.

4.  Open `NR_CELLSEARCH_RX.grc` on the receiver with the same carrier frequency, numerology and bandwidth, RX gain about 35. If the status line says the receiver is overloaded, lower a gain. Wait for the frequency search; the PCI appears in green in the Physical Cell ID window.

5.  Read the frequency offset from the status line. If you know the offset between your two radios (for example from [Experiment 23](exp23-ofdm-fundamentals-subcarriers-ifft-and-cyclic-prefix.md)), type it into **Coarse frequency correction** to skip the search.

6.  Change the PCI at the transmitter and time how long the receiver takes to show the new one. Then try μ = 0 at 5 MHz with 7.68 MS/s, and μ = 1 at 10 MHz with 15.36 MS/s, and see whether your PC keeps up.

7.  Press **Record 1 s of received IQ** and keep the file; the Exercises use it.

## Conclusion

The 5G NR downlink of [Experiment 37](exp37-5g-nr-resource-grid-ssb-data-and-control-channels.md) was made in YESDR Studio with the standard PSS and SSS, sent from the Deep Radio<sup>®</sup> Transmitter and received with the Deep Radio<sup>®</sup> Receiver, and the cell search found the physical cell ID as a phone does: the PSS gives N~ID~^(2)^, the timing and the frequency offset, and the SSS, read two symbols later, gives N~ID~^(1)^. It worked in simulation down to −10 dB SNR and over ±60 kHz of offset. With the radios it showed how much a cell search depends on the transmitter keeping time: when the PC could not give the radio samples fast enough, the frames stretched from 10 to 15.7 ms, the SSS moved away from its place, and only a receiver that looked for it elsewhere could read the cell.
