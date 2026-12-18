# Experiment 17: Carrier Recovery with the PLL and the Costas Loop

!!! info "From the book"
    Part VI, Digital Communications. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To build the two loops that every coherent receiver uses to find the carrier, a phase-locked loop (PLL) for an unmodulated carrier and a Costas loop for BPSK and QPSK, and to study them on their own: how the phase detector, the loop filter and the numerically controlled oscillator (NCO) work together, how the loop bandwidth and the damping trade speed against noise, how far apart in frequency the loop can start and still lock, and why a Costas loop locks with a 180° or 90° ambiguity. With the Deep Radio<sup>®</sup> Transmitter and Receiver, the PLL then measures the frequency error between the two radios in parts per million.

## What you will learn

-   Why a receiver must recover the carrier, and what a frequency offset and a phase offset do to the received symbols

-   The three parts of a loop (phase detector, loop filter and NCO) and how a second-order loop follows a frequency offset with no phase error left

-   How the natural frequency *f*~n~, the damping ζ and the noise bandwidth *B*~L~ set the lock time, the overshoot and the phase jitter

-   The difference between the lock-in range and the pull-in range, and why a coarse correction is needed first

-   How the Costas loop removes the modulation inside its phase detector, and why it locks at 0° or 180° (BPSK) and at multiples of 90° (QPSK)

-   How to measure the frequency error of two radios with a PLL

**Hardware:** none for Parts A and B; the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver, with antennas or a cable and a 30–40 dB attenuator, for Parts C and D. **Software:** YESDR Studio with the flowgraphs `PLL_SIM.grc`, `COSTAS_SIM.grc`, `CARRIER_TX.grc`, `PLL_RX.grc` and `COSTAS_RX.grc`, all in the `flowgraphs` folder. [Experiment 16](exp16-pulse-shaping-and-eye-diagrams.md) (pulse shaping) is the background; [Experiment 19](exp19-qpsk-link-synchronisation-and-ber-measurement.md) uses the Costas loop in a complete QPSK link. Over the air, use only 865–867 MHz and a low transmitter gain.

## The flowgraphs

Two Embedded Python blocks carry the loops: **Phase-Locked Loop (PLL)** and **Costas Loop (BPSK/QPSK)**. Both use the same loop filter and NCO (Equations 17.3 and 17.6), written out in a few lines in the block code, so that every step of the theory can be read and changed. Each block has four outputs (the input rotated by the NCO, the phase error in degrees, the NCO frequency in hertz and a lock indicator between 0 and 1) and a message port with a status line. The lock indicator is the average of cos(phase error) for the PLL, and of cos(*M* × phase error) for the Costas loop: 1 when locked, near 0 when not.

**Table 17.1: Flowgraphs of this experiment**

| **Flowgraph**    | **What it does**                                    | **Signal path**                                                                                                                                                                                                             |
|:---------|:--------------------------|:--------------------------------------------------------------------------------------------------------------|
| `PLL_SIM.grc`    | PLL on a simulated carrier, no radio                | Signal Source (tone, **Carrier offset**) → Multiply Const (**Carrier phase**) → + Noise Source (**SNR**) → Throttle (40 kHz) → PLL                                                                                          |
| `COSTAS_SIM.grc` | Costas loop on simulated symbols, no radio          | Random Source → Chunks to Symbols (BPSK or QPSK) → Rotator (offset) → Multiply Const (phase) → + Noise Source (E~s~/N~0~) → Throttle (50 ksym/s) → Costas Loop                                                              |
| `CARRIER_TX.grc` | Transmitter: a carrier, or BPSK or QPSK at 50 kbaud | Signal Source (tone at **Offset**) or Random Source → Chunks to Symbols → root-raised-cosine Interpolating FIR Filter (40 samples per symbol) × tone → Deep Radio<sup>®</sup> Sink (2 MS/s)                                        |
| `PLL_RX.grc`     | PLL on the carrier from the transmitter             | Deep Radio<sup>®</sup> Source (1.92 MS/s) → Frequency Xlating FIR Filter (shift by offset + coarse correction, ÷48: 40 kHz) → AGC → PLL                                                                                            |
| `COSTAS_RX.grc`  | Costas loop on BPSK or QPSK from the transmitter    | Deep Radio<sup>®</sup> Source → Frequency Xlating FIR Filter (÷4: 480 kS/s) → Rational Resampler (25/24: 500 kS/s) → AGC → root-raised-cosine matched filter → Symbol Sync (Gardner, 10 → 1 sample per symbol) → AGC → Costas Loop |

**Table 17.2: Controls**

| **Control**                                  | **Flowgraphs**    | **Meaning**                                                                                                      |
|:-----------------------|:---------|:---------------------------------------------------------|
| Loop natural frequency f_n (Hz)              | all except the TX | *f*~n~ of Equation (17.4); *B*~L~ = 3.33 *f*~n~ for ζ = 0.707. Default 50 Hz (PLL) and 500 Hz (Costas)           |
| Damping zeta                                 | all except the TX | ζ of Equation (17.4), default 0.707                                                                              |
| Phase detector                               | PLL               | atan2 or sin (mixer), Equation (17.2)                                                                            |
| Acquisition aid (FFT search)                 | PLL               | On: while the loop is not locked, an FFT of 8192 samples finds the carrier every 0.25 s and starts the NCO there |
| Modulation                                   | Costas, TX        | BPSK (order 2) or QPSK (order 4); must be the same at both ends                                                  |
| Costas loop                                  | Costas            | Off shows the symbols as they arrive, with the offset still in them                                              |
| Carrier offset, Carrier phase, SNR or E_s/N0 | simulations       | The channel of the simulation                                                                                    |
| Offset from the centre frequency             | TX, RX            | Where the signal sits, 100 kHz above the centre frequency, away from the DC spike; must be the same at both ends |
| Coarse frequency correction (Hz)             | RX                | Subtracted before the loop; enter the offset measured with the PLL                                               |

![The phase-locked loop and the Costas loop](images/exp17-fig1.webp)

*Figure 17.1: (a) The phase-locked loop: the phase detector compares the input with the NCO, the loop filter turns the error into a frequency and phase correction; (b) the Costas loop: the detector uses the signs of the decided symbols to remove the BPSK or QPSK modulation*

![The window of PLL_SIM](images/exp17-fig2.webp)

*Figure 17.6: The window of PLL_SIM a moment after the carrier offset was changed from 200 to 260 Hz: the loop output, its I and Q, the NCO frequency and the phase error*

![The window of COSTAS_SIM](images/exp17-fig3.webp)

*Figure 17.7: The window of COSTAS_SIM with QPSK, an offset of 300 Hz and E~s~/N~0~ = 15 dB: the turning symbols into the loop (a ring) and the four clusters after it*

## Procedure

### Part A: The PLL in simulation (`PLL_SIM.grc`)

1.  Run `PLL_SIM.grc`. With a carrier offset of 200 Hz, the loop output is a still dot on the real axis, Q is 0, the NCO shows 200 Hz and the status line says LOCKED (Figure 17.6).

2.  **Frequency step.** Change the carrier offset from 200 to 240 Hz and watch the NCO frequency and the phase error settle. Repeat with ζ = 0.5 and ζ = 1.0, and note the overshoot and the largest phase error. Compare with Equation (17.5).

3.  **Phase step.** Move **Carrier phase** by 90°. The phase error jumps and returns to 0; the NCO frequency moves for a moment and comes back.

4.  **Lock-in.** With *f*~n~ = 50 Hz, make larger and larger steps of the offset. Find the smallest step after which the phase error makes a full turn (a cycle slip) before the loop locks again. Repeat with the sin detector.

5.  **Pull-in.** Set the offset to 0 and let the loop lock, then jump it to 1500 Hz, then to 3000 Hz. Time how long the loop takes to lock, with each detector. Then switch the **Acquisition aid** on and repeat.

6.  **Noise.** Set the SNR to 0 dB. Read the spread of the phase error for *f*~n~ = 10, 50 and 400 Hz and compare with Equation (17.9). Lower the SNR until the loop no longer stays locked.

### Part B: The Costas loop in simulation (`COSTAS_SIM.grc`)

1.  Run `COSTAS_SIM.grc` (QPSK, offset 300 Hz, phase 40°, E~s~/N~0~ = 15 dB). The symbols into the loop form a ring, because the offset turns them; after the loop they form four clusters (Figure 17.7).

2.  Switch the **Costas loop** off and on again a few times, and note at which of the four angles the clusters come back each time: 45°, 135°, 225° or 315° is the correct lock only if the clusters show no rotation against the sent symbols. Repeat with BPSK (set the modulation to BPSK).

3.  Raise the offset in steps of 500 Hz up to 8 kHz, switching the loop off and on at each step. Note the largest offset at which BPSK and QPSK still lock, and compare with ±*R*~s~/(2*M*).

4.  Set a wrong modulation in the loop (QPSK symbols, BPSK loop, and the other way round). What does the constellation after the loop show?

5.  Change *f*~n~ from 50 to 5000 Hz and watch the spread of the clusters and of the NCO frequency.

### Part C: Measure the offset of your radios (`CARRIER_TX.grc` and `PLL_RX.grc`)

1.  Connect the transmitter and the receiver with a cable and a 30–40 dB attenuator, or place them 1–2 m apart with antennas. Run `CARRIER_TX.grc` with **Signal** set to **Carrier (tone)**, the centre frequency at 866 MHz and the offset at 100 kHz.

2.  Run `PLL_RX.grc` with the same centre frequency and offset, and the coarse correction at 0. The input spectrum shows the carrier as a tall line near 0 Hz.

3.  With the acquisition aid off, watch whether the loop locks by itself with *f*~n~ = 50 Hz. Then switch the aid on: the loop locks within a second.

4.  Read the NCO frequency and the offset in ppm from the status line (Equation 17.12). Record it every minute for 10 minutes, starting with cold radios, and plot the drift.

5.  Enter the measured offset as the coarse correction. The NCO frequency falls to a few hertz.

6.  Narrow the loop to *f*~n~ = 5 Hz and widen it to 500 Hz, and compare the phase error. What limits the narrowest usable loop with real radios?

### Part D: The Costas loop over the air (`CARRIER_TX.grc` and `COSTAS_RX.grc`)

1.  Set the transmitter to **QPSK**. Run `COSTAS_RX.grc` with the modulation at QPSK and the coarse correction at 0. Unless the radios happen to be within about 2 kHz of each other, the loop does not lock, or locks to a wrong frequency.

2.  Enter the offset measured in Part C as the coarse correction. The symbols after the loop form four clusters and the status line says LOCKED.

3.  Switch the loop off: the symbols spin at the remaining offset. Switch it on again, and note the angle of the lock.

4.  Repeat with BPSK at both ends. Compare how far the coarse correction may be off for BPSK and for QPSK.

**Table 17.3: Your measurements**

| **Measurement**                 | **Setting**                      | **Your value** | **Expected**                                    |
|:----------------|:-----------------|:--------|:------------------------|
| Largest phase error, 40 Hz step | f~n~ 50 Hz, ζ 0.5 / 0.707 / 1    |                | 25 / 21 / 17°                                   |
| Smallest step with a cycle slip | f~n~ 50 Hz, atan2 / sin          |                | 345 / 155 Hz                                    |
| Pull-in time from 1500 Hz       | f~n~ 50 Hz, atan2 / sin          |                | 0.3 / 2.0 s                                     |
| Phase jitter at SNR 10 dB       | f~n~ 50 Hz                       |                | 1.2°                                            |
| Largest offset that still locks | Costas, f~n~ 500 Hz, BPSK / QPSK |                | simulation 7.75 / 5 kHz; receiver 3.5 / 2.6 kHz |
| Offset of the two radios        | Part C                           |                | a few ppm                                       |
| Drift over 10 minutes           | Part C                           |                |                                                 |

## Conclusion

A phase-locked loop is a phase detector, a loop filter and an NCO in a feedback loop. With a proportional-plus-integral filter it follows a frequency offset with no phase error left, and its natural frequency and damping set how fast it locks, how much it overshoots and how much noise it lets through: the rms jitter grows with the square root of the loop bandwidth, while the lock time falls in proportion to it. A narrow loop must start close to the carrier, which is why receivers use a coarse correction or an FFT search first. The Costas loop is the same loop with a detector that removes BPSK or QPSK modulation by deciding the symbols; it pays for this with a 180° or 90° ambiguity and a smaller frequency range. With the Deep Radio<sup>®</sup> Transmitter and Receiver, the PLL also measures how far apart the two radios are, in parts per million.
