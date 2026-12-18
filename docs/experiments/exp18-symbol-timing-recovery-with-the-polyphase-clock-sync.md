# Experiment 18: Symbol Timing Recovery with the Polyphase Clock Sync

!!! info "From the book"
    Part VI, Digital Communications. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To recover the symbol timing of a BPSK or QPSK signal with the Polyphase Clock Sync, the timing-recovery block used throughout YESDR Studio: to see why the receiver must sample each symbol at the centre of its eye, how a bank of matched filters at different fractional delays finds that instant, how the timing loop follows the difference between the sample clocks of the transmitter and the receiver, and how the loop bandwidth and the number of filters set the quality of the recovered symbols.

## What you will learn

-   Why sampling away from the centre of the eye closes the constellation, and why a clock offset of a few ppm makes the best sampling instant drift

-   How a polyphase filter bank does the matched filtering and the fractional-delay interpolation in one step

-   How the timing error detector, the loop filter and the choice of filter arm form a timing-recovery loop

-   How the loop bandwidth trades tracking of a clock offset against noise, and how the number of filters sets the finest timing step

-   How timing recovery and carrier recovery ([Experiment 17](exp17-carrier-recovery-with-the-pll-and-the-costas-loop.md)) work together in a receiver

**Hardware:** none for Part A; the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver, with antennas or a cable and a 30–40 dB attenuator, for Part B. **Software:** YESDR Studio with the flowgraphs `PFB_SIM.grc`, `PFB_RX.grc` and, for the transmitter, `CARRIER_TX.grc` of [Experiment 17](exp17-carrier-recovery-with-the-pll-and-the-costas-loop.md). [Experiment 16](exp16-pulse-shaping-and-eye-diagrams.md) (pulse shaping and eye diagrams) and [Experiment 17](exp17-carrier-recovery-with-the-pll-and-the-costas-loop.md) (carrier recovery) are the background; [Experiment 19](exp19-qpsk-link-synchronisation-and-ber-measurement.md) uses the same block in a complete QPSK link.

## The flowgraphs

**Table 18.1: Flowgraphs of this experiment**

| **Flowgraph**    | **What it does**                                       | **Signal path**                                                                                                                                                                                                                                                                                               |
|:-----------------|:-------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `PFB_SIM.grc`    | Timing recovery on a simulated signal, no radio        | Random Source → Chunks to Symbols (BPSK or QPSK) → root-raised-cosine Interpolating FIR Filter (10 samples per symbol, 500 kS/s) → Delay (**Timing offset**) → MMSE Resampler (**Sample-clock offset**) → Rotator (**Carrier offset**) → + Noise (**E_s/N0**) → Throttle → Polyphase Clock Sync → Costas Loop |
| `CARRIER_TX.grc` | Transmitter of [Experiment 17](exp17-carrier-recovery-with-the-pll-and-the-costas-loop.md): BPSK or QPSK at 50 kbaud | set **Signal** to BPSK or QPSK                                                                                                                                                                                                                                                                                |
| `PFB_RX.grc`     | Timing recovery on the signal from the transmitter     | Deep Radio<sup>®</sup> Source (1.92 MS/s) → Frequency Xlating FIR Filter (÷4: 480 kS/s) → Rational Resampler (25/24: 500 kS/s, 10 samples per symbol) → AGC → Polyphase Clock Sync → Costas Loop                                                                                                                  |

**Table 18.2: Controls and displays**

| **Control or display**                                                  | **Meaning**                                                                                                                   |
|:------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------|
| Timing loop bandwidth (rad/symbol)                                      | Loop bandwidth of the Polyphase Clock Sync, default 0.0628 = 2π/100                                                           |
| Fixed sampling: sample of the symbol                                    | For comparison: which of the 10 samples of each symbol the **Fixed sampling** display keeps (Keep M in N, no timing recovery) |
| Modulation, Costas loop natural frequency                               | The Costas loop of [Experiment 17](exp17-carrier-recovery-with-the-pll-and-the-costas-loop.md) after the timing recovery                                                                    |
| Sample-clock offset, Timing offset, Carrier offset, E_s/N0              | The channel of the simulation                                                                                                 |
| Fixed sampling / After the Polyphase Clock Sync / After the Costas loop | The three constellations, one sample per symbol                                                                               |
| Timing error (TED output)                                               | Equation (18.3): noise around 0 when the loop is locked                                                                       |
| Filter arm in use                                                       | The arm index *k*, 0 to 32: steady for a fixed timing offset, a sawtooth for a clock offset                                   |
| Clock: filter-bank rate, clock offset (calibrated)                      | The rate *r* of Equation (18.4) and the clock offset of Equation (18.5) in ppm                                                |

![The Polyphase Clock Sync](images/exp18-fig1.webp)

*Figure 18.1: The Polyphase Clock Sync: a bank of N matched filters, each delayed by a further 1/N of a sample; the timing error detector and the loop filter choose the arm and keep one sample per symbol*

![The window of PFB_SIM](images/exp18-fig2.webp)

*Figure 18.4: The window of PFB_SIM (QPSK, 200 ppm, timing offset 3 samples, 20 dB): fixed sampling, after the Polyphase Clock Sync and after the Costas loop; the timing error, the clock readout and the filter arm in use*

![The window of PFB_RX](images/exp18-fig3.webp)

*Figure 18.5: The window of PFB_RX with a model transmitter 3 ppm off and the coarse correction entered: the filter arm drifts slowly as the sample clocks differ*

## Procedure

### Part A: Timing recovery in simulation (`PFB_SIM.grc`)

1.  Run `PFB_SIM.grc` (QPSK, sample-clock offset 200 ppm, timing offset 3 samples, E~s~/N~0~ = 20 dB). The constellation after the Polyphase Clock Sync shows four tight clusters, possibly rotated; after the Costas loop they sit at 45°, 135°, 225° and 315° (Figure 18.4).

2.  **Fixed sampling.** Set the sample-clock offset to 0. Step **Fixed sampling: sample of the symbol** from 0 to 9 and find the sample at which the **Fixed sampling** constellation is tightest. Then change the timing offset: the best sample moves, and the Polyphase Clock Sync follows by itself.

3.  **Clock offset.** Set the sample-clock offset back to 200 ppm. The fixed-sampling constellation now opens and closes about ten times a second, while the output of the Polyphase Clock Sync stays clean. Watch the filter arm: a sawtooth. Read the clock offset in ppm and compare with the setting. Repeat for −200, 1000 and 5000 ppm.

4.  **Loop bandwidth.** At 5000 ppm, reduce the loop bandwidth step by step to 0.001. Note when the loop no longer keeps up. At 0 ppm and E~s~/N~0~ = 10 dB, compare the spread of the clusters at 0.01 and at 0.3.

5.  **Number of filters.** Stop the flowgraph, change the variable **nfilts** from 32 to 4, run it at E~s~/N~0~ = 40 dB and compare the clusters with 32 filters.

### Part B: Timing recovery over the air (`CARRIER_TX.grc` and `PFB_RX.grc`)

1.  Run `CARRIER_TX.grc` with **Signal** set to **QPSK**, at 866 MHz with an offset of 100 kHz.

2.  Run `PFB_RX.grc` with the same settings, and enter the frequency offset of the two radios measured in [Experiment 17](exp17-carrier-recovery-with-the-pll-and-the-costas-loop.md) (Part C) as the coarse correction.

3.  Compare the three constellations. Fixed sampling turns and smears; after the Polyphase Clock Sync the clusters are tight but turn with the remaining carrier offset; after the Costas loop they stand still.

4.  Watch the filter arm. The sample clocks of your two radios differ by a few ppm, so the arm drifts slowly through the bank. Note the direction and how long one pass takes, and work out the clock offset from Equation (18.1).

5.  Repeat with BPSK at both ends.

**Table 18.4: Your measurements**

| **Measurement**                       | **Setting**             | **Your value** | **Expected**           |
|:--------------------------------------|:------------------------|:---------------|:-----------------------|
| Best fixed sample (no clock offset)   | timing offset 3 samples |                | depends on the offset  |
| Period of the fixed-sampling fade     | 200 ppm                 |                | 0.1 s                  |
| Clock offset shown                    | 200 / 1000 / 5000 ppm   |                | about the setting      |
| Smallest loop bandwidth that keeps up | 5000 ppm                |                | between 0.005 and 0.01 |
| Arm drift over the air                | Part B                  |                | slow: a few ppm        |

## Conclusion

A receiver must take each symbol at the centre of its eye; half a symbol off, the constellation is lost, and a clock offset of a few hundred ppm moves the right instant through a whole symbol in a fraction of a second. The Polyphase Clock Sync solves both with one block: a bank of matched filters at fractional delays, a timing error detector built from their derivatives, and a loop that picks the arm and follows the rate. A loop bandwidth near 2π/100 and 32 filters suit most links; a narrower loop needs a smaller clock offset, and more filters help only at high SNR. Followed by the Costas loop of [Experiment 17](exp17-carrier-recovery-with-the-pll-and-the-costas-loop.md), it gives clean symbols from two radios that share neither a carrier nor a clock.
