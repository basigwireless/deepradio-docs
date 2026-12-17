# Experiment 35: LTE Cell Search: PSS, SSS and the Physical Cell ID

!!! info "From the book"
    Part XI, 4G LTE. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To send an LTE downlink with standard synchronisation and reference signals from the Deep Radio<sup>®</sup> Transmitter, and to find its physical cell ID, frame timing and frequency offset with the Deep Radio<sup>®</sup> Receiver, live in YESDR Studio, as a phone does when it first looks for a cell; and to read the PCI of a real LTE cell in the same way.

## What you will learn

-   How the SSS completes the physical cell ID and tells subframe 0 from subframe 5

-   What an LTE FDD frame holds: PSS, SSS, cell-specific reference signals, PBCH, control region and data

-   How a receiver finds the PSS when it does not know the frequency offset, and why a Zadoff–Chu PSS makes this harder

-   How to tune to a real cell from its EARFCN and compare the PCI with the one a phone shows

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver, joined by a cable with 30–40 dB of attenuation; for a real cell, the Deep Radio<sup>®</sup> Receiver with its antenna. **Software:** YESDR Studio with `LTE_TX.grc`, `LTE_CELLSEARCH_RX.grc` and `LTE_SIM.grc`.

## The flowgraphs

**The flowgraphs of this experiment**

| **Flowgraph**                           | **Controls**                                                                                                                                                                          | **What it does and shows**                                                                                                                                                                                                                                                                                                                                        |
|:----------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| LTE_TX (Deep Radio<sup>®</sup> Transmitter)         | carrier frequency, TX gain, Transmit; bandwidth (6, 15, 25 or 50 RB); PCI 0–503; antenna ports 1, 2, 4; PSS/SSS power; control region and data on/off and power; TX sample rate; Save | The LTE Downlink Generator builds the frame of Figure 35.1 and sends it through `deep_radio_sink`. Spectrum, waterfall, \|*x*\| over one frame, a window with the resource grid, and a status line: carrier, FFT, PCI, ports, and whether the PC keeps up with the radio.                                                                                         |
| LTE_CELLSEARCH_RX (Deep Radio<sup>®</sup> Receiver) | carrier frequency, RX gain, EARFCN of a real cell, coarse frequency correction, PSS detection, Record 1 s                                                                             | Deep Radio<sup>®</sup> Receiver at 1.92 MS/s, tuned to the carrier frequency or to the EARFCN (bands 1, 2, 3, 5, 7, 8, 20, 28, 40, 41). CELL ID box, PCI of each PSS/SSS pair, a status line (PSS, SSS, subframe, frequency offset, power, SNR), the equalised PSS and SSS, the SSS correlation over the 168 values of *N*~ID~^(1)^, spectrum, waterfall and the Physical Cell ID window. |
| LTE_SIM (no radios)                     | the controls of LTE_TX, frequency offset, noise amplitude, PSS detection                                                                                                              | The generator, decimated to 1.92 MS/s, with an offset and noise, into the cell search.                                                                                                                                                                                                                                                                            |

**TX sample rate.** The FFT size is the sample rate over 15 kHz: 256 at 3.84 MS/s (6 or 15 RB), 512 at 7.68 MS/s (up to 25 RB), 1024 at 15.36 MS/s (up to 50 RB). The 1.92 MS/s of a 6-RB cell is below what the Deep Radio<sup>®</sup> Transmitter accepts, so 3.84 MS/s is the lowest choice. Change it before running the flowgraph.

**EARFCN.** A cell’s downlink frequency is given by its E-UTRA absolute radio frequency channel number (TS 36.101, section 5.7.3): *F*~DL~ = *F*~DL,low~ + 0.1 MHz × (*N*~DL~ − *N*~Offs-DL~), for example 869 MHz + 0.1 MHz × (*N* − 2400) in band 5. Phones and cell-info apps show the EARFCN; type it in and the receiver tunes there (0 uses the frequency slider).

## Procedure

1.  **Simulation first.** Open `LTE_SIM.grc` and run it. It starts with a 23 kHz offset, so the receiver first sweeps the frequency; within a second the CELL ID box shows PCI 1. Change the PCI, the antenna ports and the bandwidth and watch the cell search follow. Raise the noise until the PCI is lost and note the SNR on the SSS at that point.

2.  **Connect the radios by cable** through 30–40 dB of attenuation, Deep Radio<sup>®</sup> Transmitter to Deep Radio<sup>®</sup> Receiver. A 1.4 MHz LTE carrier at 866 MHz fits in the 865–867 MHz licence-free band, but it is an LTE signal: on the air, keep the power to what the band allows, or stay on the cable.

3.  Open `LTE_TX.grc`, keep the TX sample rate at 3.84 MS/s, run it with 6 RB, PCI 1, 1 port, carrier 866 MHz, TX gain about 40. The status line should say the radio keeps up.

4.  Open `LTE_CELLSEARCH_RX.grc` with the same frequency, EARFCN 0 and RX gain about 30. Wait for the PCI in green. Read the frequency offset and the subframe of each SSS from the status line.

5.  Change the PCI and the number of ports at the transmitter. Try 15 RB at 3.84 MS/s and 25 RB at 7.68 MS/s: the receiver still sees only the middle 1.08 MHz and finds the cell all the same.

6.  **A real cell.** On an Android phone, find the EARFCN and PCI of the LTE cell it uses, with a cell-info app (for example NetMonster or Network Cell Info) or the phone’s service menu (dial \*#0011# on Samsung phones). The Deep Radio<sup>®</sup> Receiver reaches about 1.7 GHz, so take a cell in band 5 (EARFCN 2400–2649, 869–894 MHz), band 8 (3450–3799, 925–960 MHz), band 20 or band 28. Band 3 (1805–1880 MHz) is just beyond the Deep Radio<sup>®</sup> Receiver, and the 2.3 and 2.5 GHz bands 40 and 41 are out of reach (and TDD, which this receiver does not handle). Stop the transmitter, put the Deep Radio<sup>®</sup> Receiver antenna near a window, type the EARFCN into `LTE_CELLSEARCH_RX.grc` and raise the RX gain until the PCI appears. Compare it with the phone’s PCI. Only receive: never transmit in a cellular band.

7.  Press **Record 1 s of received IQ** and keep the file for the Exercises.

## Conclusion

The first stage of a phone’s cell search ran live in YESDR Studio: an LTE downlink with PSS, SSS and reference signals was sent from the Deep Radio<sup>®</sup> Transmitter, and the Deep Radio<sup>®</sup> Receiver at 1.92 MS/s found the PCI, the frame timing (from the subframe-0/5 swap of the SSS) and the frequency offset. The same receiver reads real LTE cells from their EARFCN. The Zadoff–Chu PSS, which gives such a sharp timing peak, needed care in the frequency search: shifted by whole subcarriers, it still correlates, so the SSS has to confirm the right frequency.
