# Experiment 42: 5G NR MIB Decoding: the Physical Broadcast Channel

!!! info "From the book"
    Part XII, 5G NR. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To put a standard MIB on the PBCH of the 5G NR downlink of [Experiment 41](exp41-5g-nr-cell-search-pss-sss-and-the-physical-cell-id.md), and to decode it with the Deep Radio<sup>®</sup> Receiver: the system frame number, the SSB index and half frame, and where CORESET#0 and SIB1 are.

## Overview

The PCI of [Experiment 41](exp41-5g-nr-cell-search-pss-sss-and-the-physical-cell-id.md) is only the first thing a phone learns. Next it reads the **PBCH**, the two-and-a-half symbols of the SSB around the SSS, which carry the **master information block** (MIB): the system frame number and where to look for the system information of SIB1. This experiment adds it to the flowgraphs of [Experiment 41](exp41-5g-nr-cell-search-pss-sss-and-the-physical-cell-id.md). `NR_MIB_TX.grc`, `NR_MIB_RX.grc` and `NR_MIB_SIM.grc` do everything that the three flowgraphs of [Experiment 41](exp41-5g-nr-cell-search-pss-sss-and-the-physical-cell-id.md) did, and the transmitter now puts a real, standard MIB on the PBCH, which the receiver decodes. [Experiment 38](exp38-lte-mib-decoding-the-physical-broadcast-channel.md) does the same for LTE; the table at the end of this experiment compares the two.

## What you will learn

-   What the NR MIB holds and what the PBCH adds to it

-   The PBCH chain of NR: CRC24C, polar code, rate matching, scrambling, and the PBCH DMRS

-   How a successive cancellation list decoder reads a polar code, even when part of the coded bits is not seen

-   How the LTE and NR broadcast channels differ

**Hardware:** as in [Experiment 41](exp41-5g-nr-cell-search-pss-sss-and-the-physical-cell-id.md). **Software:** YESDR Studio with `NR_MIB_TX.grc`, `NR_MIB_RX.grc` and `NR_MIB_SIM.grc`.

## Procedure

1.  Open `NR_MIB_SIM.grc` and run it (μ = 0, SSB test carrier). After the PCI, the MIB box shows the SFN, CORESET#0, SearchSpace#0 and the other fields. Change controlResourceSetZero and cellBarred at the transmitter and watch the receiver follow. Raise the noise until the MIB fails, and compare with the SNR at which the PCI is lost.

2.  With the radios, as in [Experiment 41](exp41-5g-nr-cell-search-pss-sss-and-the-physical-cell-id.md): `NR_MIB_TX.grc` at 3.84 MS/s with the SSB test carrier, `NR_MIB_RX.grc` on the receiver. Note that the SFN steps by 10 every 0.1 s, the time between two reads.

3.  Set μ = 1 and see the MIB box explain why the MIB is no longer read.

## Conclusion

The receiver of [Experiment 41](exp41-5g-nr-cell-search-pss-sss-and-the-physical-cell-id.md) went one step further and decoded the MIB from the PBCH: a polar-coded block of 56 bits, spread over 3.6 MHz, of which the Deep Radio<sup>®</sup> Receiver at 2.4 MS/s sees little more than half. The list decoder recovers it all the same, and the MIB gives the SFN and where CORESET#0 and SIB1 are, the next steps of a phone.
