# Experiment 38: LTE MIB Decoding: the Physical Broadcast Channel

!!! info "From the book"
    Part XI, 4G LTE. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To put a standard master information block (MIB) on the PBCH of the LTE downlink of [Experiment 37](exp37-lte-cell-search-pss-sss-and-the-physical-cell-id.md), and to decode it with the Deep Radio<sup>®</sup> Receiver: the cell’s bandwidth, PHICH configuration, system frame number and number of antenna ports, from the Deep Radio<sup>®</sup> Transmitter or from a real LTE cell.

## What you will learn

-   What the 24 bits of the LTE MIB say and why a phone needs them first

-   The PBCH chain: CRC with an antenna-port mask, tail-biting convolutional code, rate matching over 40 ms, scrambling

-   Transmit diversity (SFBC) with 2 and 4 antenna ports, and how a receiver combines it

-   How a Viterbi decoder for a tail-biting code works, and how the receiver learns the number of ports and the 2 low bits of the SFN without them being sent as bits

**Hardware:** as in [Experiment 37](exp37-lte-cell-search-pss-sss-and-the-physical-cell-id.md). **Software:** YESDR Studio with `LTE_MIB_TX.grc`, `LTE_MIB_RX.grc` and `LTE_MIB_SIM.grc`.

## The flowgraphs

**The flowgraphs of this experiment**

| **Flowgraph**                       | **Controls**                                                                 | **What it does and shows**                                                                                                                                                |
|:------------------------------------|:-----------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| LTE_MIB_TX (Deep Radio<sup>®</sup> Transmitter) | as LTE_TX of [Experiment 37](exp37-lte-cell-search-pss-sss-and-the-physical-cell-id.md), and the MIB: phich-Duration, phich-Resource      | The frame of [Experiment 37](exp37-lte-cell-search-pss-sss-and-the-physical-cell-id.md) with the MIB on the PBCH. The SFN counts every 10 ms; the dl-Bandwidth follows the bandwidth setting.                                          |
| LTE_MIB_RX (Deep Radio<sup>®</sup> Receiver)    | as LTE_CELLSEARCH_RX of [Experiment 37](exp37-lte-cell-search-pss-sss-and-the-physical-cell-id.md)                                        | The cell search, and the MIB: a MIB box, the MIB in the Physical Cell ID window (Figure 38.1), RSRP from the CRS of port 0, and the PBCH QPSK points once the CRC passes. |
| LTE_MIB_SIM (no radios)             | the controls of LTE_MIB_TX, frequency offset, noise amplitude, PSS detection | The generator, decimated to 1.92 MS/s, with an offset and noise, into the receiver.                                                                                       |

## Procedure

1.  **Simulation first.** Open `LTE_MIB_SIM.grc` and run it. Within a second the CELL ID box shows PCI 1 and the MIB box the bandwidth, PHICH, SFN and number of ports. Change the antenna ports (1, 2, 4), the bandwidth and phich-Resource and watch the MIB follow. Raise the noise until the MIB fails, then until the PCI is lost.

2.  With the radios connected as in [Experiment 37](exp37-lte-cell-search-pss-sss-and-the-physical-cell-id.md), run `LTE_MIB_TX.grc` (3.84 MS/s, 6 RB, 866 MHz) and `LTE_MIB_RX.grc`. Check that the MIB shows the bandwidth, PHICH settings and number of ports that you set, and that the SFN counts up by 10 every 0.1 s.

3.  Set 2 and then 4 antenna ports. Watch the PBCH points in the constellation display: they form a clean QPSK only once the receiver combines the ports as Equation (38.2) does.

4.  **A real cell.** Tune `LTE_MIB_RX.grc` to the EARFCN of a real cell, as in [Experiment 37](exp37-lte-cell-search-pss-sss-and-the-physical-cell-id.md), and read its bandwidth, PHICH settings and number of antenna ports from the MIB. Only receive.

## Conclusion

The MIB of an LTE cell was sent and decoded live: 24 bits, protected by a CRC whose mask tells the number of antenna ports, a tail-biting convolutional code and 16-fold repetition over 40 ms, sent with transmit diversity when the cell has 2 or 4 ports. The Deep Radio<sup>®</sup> Receiver at 1.92 MS/s read it down to about −6 dB SNR, and two recordings of real base stations showed that the decoder follows the standard.
