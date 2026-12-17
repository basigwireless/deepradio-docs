# Experiment 19: Higher-Order QAM: 16- to 256-QAM

!!! info "From the book"
    Part VI, Digital Communications. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To send a text file over the air with quadrature amplitude modulation (QAM) of order 16, 64, 128 and 256 using the YESDR Studio flowgraphs `QAM_TX.grc` and `QAM_RX.grc`, to see how the bit rate grows and the noise margin shrinks as the order rises, and to measure the modulation error ratio (MER) and the bit error rate (BER) of each order.

## What you will learn

-   How QAM carries 4 to 8 bits per symbol by using both the amplitude and the phase of the carrier, at the same symbol rate and bandwidth as the QPSK link of [Experiment 17](exp17-qpsk-link-synchronisation-and-ber-measurement.md).

-   How square (16, 64, 256) and cross (128) constellations are built, and why the distance between points falls as the order rises.

-   Why a QAM receiver must control the gain exactly, and how it recovers the carrier phase of a dense constellation.

-   How differential coding of the quadrant removes the 90° phase ambiguity of QAM.

-   What the MER is, how it relates to *E*~s~/*N*~0~, and how much MER each order needs.

-   Why scrambling is needed and why the transmitter must be backed off for QAM.

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver, with antennas a short distance apart, or connected by a cable with a 30–40 dB attenuator; the higher orders need a strong, clean signal. **Software:** YESDR Studio with `QAM_TX.grc`, `QAM_RX.grc` and `tx_message.txt`. Do [Experiment 17](exp17-qpsk-link-synchronisation-and-ber-measurement.md) first: the two flowgraphs use its frames, Text Receiver, receiver front end and controls.

## The flowgraphs

`QAM_TX.grc` and `QAM_RX.grc` are built from `QPSK_TX.grc` and `qpsk_Rx.grc` (Figures 17.1 and 17.2, Tables 17.3 to 17.6); Tables 19.2 and 19.3 list what is different. Both have a **QAM order** chooser (16, 64, 128 or 256), which must be the same at both ends; restart both flowgraphs after changing it. Channel coding is not offered.

**Table 19.2: The QAM transmitter (changes from QPSK_TX.grc)**

| **Block**                    | **What it does**                                                                                                                                                                                                                                                                                |
|:-----------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Frame Builder                | As in [Experiment 17](exp17-qpsk-link-synchronisation-and-ber-measurement.md), with **scramble** = 1: the bits after the access code are scrambled.                                                                                                                                                                                                       |
| QAM Mapper (Embedded Python) | Takes the frame bytes, cuts the bits into groups of *k*, and maps each group to a point of Figure 19.1 (2 differential quadrant bits, *k* − 2 bits for the point, Equation 19.3). Replaces the Constellation Modulator, whose differential coding works on whole symbols and does not suit QAM. |
| Root Raised Cosine Filter    | Interpolates by sps = 25 and shapes the symbols with the RRC pulse (α = 0.35, 11 × 25 taps), as the Constellation Modulator did for QPSK.                                                                                                                                                       |
| Multiply Const               | 0.4 (instead of 0.5), for the higher peak-to-average power of QAM.                                                                                                                                                                                                                              |
| QAM order (chooser)          | 16, 64, 128 or 256; it can be changed while the flowgraph runs.                                                                                                                                                                                                                                 |

**Table 19.3: The QAM receiver (changes from qpsk_Rx.grc)**

| **Block**                                                     | **What it does**                                                                                                                                                                                                                                                                                                                                                                                               |
|:--------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Source, Xlating FIR, AGC, FLL Band-Edge, Polyphase Clock Sync | Unchanged: they do not depend on the constellation. The clock sync outputs one sample per symbol.                                                                                                                                                                                                                                                                                                              |
| QAM Demapper (Embedded Python)                                | Replaces the Costas Loop, Constellation Decoder, Differential Decoder, Map and Unpack K Bits. Normalises the gain, finds the frequency and phase (fourth-power FFT and Equation 19.6, then the per-symbol loop of Equation 19.7), decides the nearest point, undoes the differential quadrant coding and outputs *k* bits per symbol. Its other outputs are the corrected symbols and the MER (Equation 19.5). |
| Text Receiver and BER                                         | As in [Experiment 17](exp17-qpsk-link-synchronisation-and-ber-measurement.md), with **scramble** = 1, and decimation 800 × *k* (100 readings per second at every order).                                                                                                                                                                                                                                                                                                 |
| QT GUI Constellation Sink                                     | Shows the symbols after the QAM Demapper, on a fixed scale of ±1.6.                                                                                                                                                                                                                                                                                                                                            |
| Signal quality (Number Sink)                                  | Shows the MER in dB.                                                                                                                                                                                                                                                                                                                                                                                           |
| QAM order (chooser), bits_per_sym                             | The order, and *k* for the Text Receiver.                                                                                                                                                                                                                                                                                                                                                                      |
| Phase loop gain (slider)                                      | 0.05–1.0 (0.25): bandwidth of the decision-directed loop of Equation (19.7).                                                                                                                                                                                                                                                                                                                                   |

## Procedure

### Part A: 16-QAM

1.  Connect the transmitter and receiver over a short distance, or with a cable and a 30–40 dB attenuator. Over the air use only the licence-exempt 865–867 MHz band at low power.

2.  Open `QAM_TX.grc`, set **QAM order** to 16-QAM and run it at 866 MHz with TX VGA gain 30 dB. Open `QAM_RX.grc`, set 16-QAM and run it.

3.  In the RX spectrum the signal is the same 108 kHz block as in [Experiment 17](exp17-qpsk-link-synchronisation-and-ber-measurement.md). Adjust **rf_gain** so that it is about 30 dB above the noise floor, without raising the noise floor.

4.  When the receiver locks, the constellation shows 16 compact clusters, and the frame count and the text file progress as in [Experiment 17](exp17-qpsk-link-synchronisation-and-ber-measurement.md). Note the MER.

5.  If the constellation shows **rings** instead of clusters (three rings for 16-QAM, at the three amplitudes of the points), the gain is right but the phase is not locked: the MER reads low (about 11 dB for 16-QAM) and most frames fail their CRC. Wait a second for the frequency search; if the rings stay, raise the **Phase loop gain** to 0.4–0.6, and check that the FLL is not disturbed by a signal far too strong (reduce rf_gain) or a large offset (fine_tune in 1 kHz steps).

6.  Press Reset BER, wait 10 s and record the MER, the BER and the frames with a CRC error in Table 18.4. Check rx_message.txt with `cmp` as in [Experiment 17](exp17-qpsk-link-synchronisation-and-ber-measurement.md).

### Part B: 64-, 128- and 256-QAM

1.  Stop both flowgraphs, set the QAM order to 64-QAM at both ends and run them again. Record the MER, BER and frames with a CRC error in Table 19.4, and note how the constellation looks.

2.  Repeat for 128-QAM and 256-QAM. Is the MER the same for every order? Which orders deliver the complete file?

3.  If 256-QAM fails, try to raise the MER: adjust rf_gain (too low adds noise, too high distorts the outer points), shorten the distance, use the cable, or reduce the TX VGA gain if the outer points look compressed.

**Table 19.4: MER and BER of each order at the same signal level**

| **Order** | **MER (dB)** | **BER** | **CRC errors (%)** | **BER from Fig. 19.2 at MER** | **File received?** |
|:----------|:-------------|:--------|:-------------------|:------------------------------|:-------------------|
| 16-QAM    |              |         |                    |                               |                    |
| 64-QAM    |              |         |                    |                               |                    |
| 128-QAM   |              |         |                    |                               |                    |
| 256-QAM   |              |         |                    |                               |                    |

### Part C: MER and BER against transmit power

1.  With 16-QAM, reduce the TX VGA gain in steps of 2 dB from the value of Part A. At each step press Reset BER, wait 10 s and record the MER and BER in Table 18.5.

2.  Repeat with 64-QAM, starting from the same gain.

3.  Plot the measured BER against the measured MER on a copy of Figure 19.2 (MER on the *E*~s~/*N*~0~ axis). How close are your points to the curves?

**Table 19.5: MER and BER against transmit gain**

| **tx_vga (dB)** | **16-QAM MER (dB)** | **16-QAM BER** | **64-QAM MER (dB)** | **64-QAM BER** |
|:----------------|:--------------------|:---------------|:--------------------|:---------------|
|                 |                     |                |                     |                |
|                 |                     |                |                     |                |
|                 |                     |                |                     |                |
|                 |                     |                |                     |                |
|                 |                     |                |                     |                |
|                 |                     |                |                     |                |

### Part D: Impairments seen on the constellation

1.  **Frequency error.** With 64-QAM running, move fine_tune by 1 kHz steps. Watch the constellation turn into rings while the loops pull in, and note the offset at which the receiver no longer locks.

2.  **Receiver overload.** Raise rf_gain to its maximum. Look for outer points pulled inwards (compression) and a falling MER, then set it back.

3.  **Transmitter overload.** In `QAM_TX.grc` change the Multiply Const from 0.4 to 0.9 and run again with 64-QAM. Compare the MER with the value of Part B and explain the difference. Set it back to 0.4.

4.  **Phase ambiguity.** Stop and start the transmitter several times. The constellation looks the same, but it may have locked in a different quadrant; the text stays correct (Equation 19.3).

### Part E: The fastest reliable order

1.  Place the antennas at two or three distances (or use two attenuator values). At each, find the highest QAM order that delivers the complete file with fewer than 10 % of frames with a CRC error, and note its text rate from Table 18.1.

2.  Compare with the QPSK link of [Experiment 17](exp17-qpsk-link-synchronisation-and-ber-measurement.md) at the same place.

## Conclusion

QAM increases the bit rate in a fixed bandwidth by using more points: from 320 kbit/s with 16-QAM to 640 kbit/s with 256-QAM in the 108 kHz of the QPSK link. Each extra bit per symbol costs about 3 dB of SNR, so 256-QAM needs about 12 dB more MER than 16-QAM. The receiver must hold the gain and phase much more precisely than for QPSK; scrambling, a fourth-power phase estimate followed by decision-directed tracking, and differential coding of the quadrant make this possible with simple blocks. The MER measured by the receiver tells which order a link can carry.
