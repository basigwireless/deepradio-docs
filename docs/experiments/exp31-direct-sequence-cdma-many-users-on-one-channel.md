# Experiment 31: Direct-Sequence CDMA: Many Users on One Channel

!!! info "From the book"
    Part VIII, CDMA. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To build a direct-sequence code-division multiple-access (CDMA) downlink, in which one transmitter (the base station) sends a pilot and four users at the same time on the same frequency, and a receiver separates all four again by their codes; and to see what makes this work and what limits it: the processing gain of spreading, the orthogonality of Walsh codes against the near-orthogonality of random codes, the near-far effect, multipath and the RAKE receiver, and resistance to a jammer.

## What you will learn

-   How spreading with a code of SF chips turns a narrowband signal into a wideband one, and how despreading turns it back while spreading everything else

-   Why Walsh codes keep users apart exactly, and why random codes do not, especially when one user is much weaker than the others (near-far)

-   What the pilot is for: finding the signal (code phase and frequency), timing, and a phase reference for coherent detection

-   How a delayed copy of the signal breaks the orthogonality, and how a RAKE receiver collects the energy of several paths

-   How much a narrowband jammer can be suppressed: the processing gain

**Hardware:** the Deep Radio<sup>®</sup> Transmitter (HackRF) and Receiver (RTL-SDR) with antennas, or a cable with a 30–40 dB attenuator; or nothing for the simulation. **Software:** YESDR Studio with the Deep Radio<sup>®</sup> blocks and the flowgraphs `CDMA_TX.grc`, `CDMA_RX.grc` and `CDMA_SIM.grc`. Use only 865–867 MHz and a low TX gain.

## The flowgraphs

### Base station: CDMA_TX

The **CDMA Base Station**, an Embedded Python block, builds each 16.4 ms frame: the pilot plus every user whose power (**User k power**, relative to the pilot; −40 dB = off) is on, each with 64 bits from its text (**Text of user k**); multiplies by the scrambling code; shapes with a root-raised cosine; and shifts the band by the **CDMA band centre** (default +300 kHz). The **Codes** chooser selects Walsh or random PN codes. A **Deep Radio<sup>®</sup> Sink** (HackRF, 2 MS/s) and a spectrum display follow: the spectrum is 340 kHz wide whatever the number of users.

### Receiver: CDMA_RX

**Deep Radio<sup>®</sup> Source** (RTL-SDR, 1.92 MS/s), a **Frequency Xlating FIR Filter** (the band centre plus the **Coarse frequency correction** to 0 Hz, decimation by 2) and a **Rational Resampler** (25/24, to 1 MS/s) feed the **CDMA Receiver**, an Embedded Python block. It applies a matched filter, acquires the pilot (in a background thread, about 0.2 s per attempt, ±12 kHz), then decodes every frame: timing, frequency, paths and RAKE (**Paths**), despreading of all four users with the selected **Codes**, channel estimate from the pilot over 9 symbols, decisions and CRC-8. The displays show:

-   the despread symbols of the **User shown** (a constellation; the pilot has amplitude 1);

-   the energy on each of the 64 Walsh codes, relative to the pilot (a vector sink): the pilot at code 0, the users at 7, 23, 39, 55;

-   the pilot correlation against delay, ±32 chips (a vector sink): the paths of the channel;

-   the SINR of each user after despreading (a number sink), the status, and the received texts.

The block’s core for one frame, in short:

```python
y = x[t + 4 * chips] * conj(SCR)           # prompt samples, scrambling removed
Y = y.reshape(64, 64)                      # 64 symbols of 64 chips
pilot = Y.sum(axis=1) / 64                 # Walsh 0: the channel, symbol by symbol
h = moving_average(pilot, 9)
W = Y @ H64 / 64                           # all 64 Walsh codes at once
z = (Y @ code[k]) / 64                     # user k, despread
bits = real(conj(h) * z) < 0               # coherent BPSK decisions
```

### Simulation: CDMA_SIM

The base station block, a channel of standard blocks and the receiver block: an **echo** (Delay and Multiply Const: **Echo delay** in chips, **Echo level**), a frequency offset, a **Jammer** (a tone, its level relative to the whole signal and its offset from the band centre) and noise (**SNR per chip**, in 250 kHz).

**Table 31.2: Flowgraphs and controls**

| **Flowgraph or control**                  | **What it does**                                                                                                                        |
|:------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------|
| `CDMA_TX.grc`                             | CDMA Base Station, Deep Radio<sup>®</sup> Sink (HackRF), spectrum, status                                                                           |
| `CDMA_RX.grc`                             | RTL-SDR, Frequency Xlating FIR Filter, Rational Resampler, CDMA Receiver, constellation, Walsh energies, pilot correlation, SINR, texts |
| `CDMA_SIM.grc`                            | Base station, channel (echo, frequency offset, jammer, noise), receiver; no radios                                                      |
| Codes                                     | Walsh-Hadamard (orthogonal) or random PN; the same at both ends                                                                         |
| User k power                              | Amplitude of user k relative to the pilot, in dB; −40 dB switches the user off                                                          |
| Text of user k                            | What user k sends (press Enter)                                                                                                         |
| CDMA band centre                          | Offset of the band from the centre frequency, the same at both ends (default 300 kHz)                                                   |
| User shown                                | Whose despread symbols the constellation shows                                                                                          |
| Paths                                     | RAKE (up to 3 paths combined) or the strongest path only                                                                                |
| Acquisition                               | How far above the average the correlation peak must stand (default 5 times)                                                             |
| SNR, frequency offset, echo, jammer (SIM) | The simulated channel                                                                                                                   |

## Procedure

### Part A: In the simulation

1.  Run `CDMA_SIM.grc` (SNR per chip 10 dB, frequency offset −4.5 kHz). Within a second the status reads LOCKED with the frequency offset; all four texts arrive. Look at the Walsh energies: where are the users, and how far down are the unused codes?

2.  Lower the SNR per chip in steps of 1 dB to −8 dB. Note the SINR and the frames lost. At what SNR do frames begin to fail? Compare with *E*~b~/*N*~0~ = SNR + 11.1 dB and [Experiment 18](exp18-bpsk-text-link-over-the-air.md).

3.  Set the SNR to 30 dB. Lower user 1 to −10, −20, −25 dB. Note its SINR. Switch **Codes** to random PN and repeat. Watch the Walsh energies: why do PN users fill all 64 codes?

4.  Back to Walsh codes and equal powers, SNR 0 dB. Add an echo of 3 chips at −1 dB. What appears in the pilot correlation? Note the SINR and the frames lost with **Paths** on RAKE and on the strongest path only.

5.  SNR 20 dB, no echo. Switch on the jammer and raise it from −10 dB to +10 dB. At what level does the link fail? Compare with the processing gain.

### Part B: With the radios

1.  Run `CDMA_TX.grc` and `CDMA_RX.grc` at 866 MHz with the same band centre and codes. Start with a low TX gain. If the status keeps SEARCHING, set the coarse frequency correction (the search covers ±12 kHz).

2.  Change the texts and the powers at the base station; switch users off and on. Watch the Walsh energies and the SINR at the receiver.

3.  Lower the TX gain (or add attenuation) until frames begin to fail. Note the SINR. Then switch off three users: why does the remaining user work at a lower TX gain?

4.  Move the antennas, or stand between them. Do paths appear in the pilot correlation? (At 250 kchip/s one chip is 4 μs, 1.2 km of path difference: indoor echoes fall within one chip.)

**Table 31.3: Your measurements**

| **Condition**           | **SINR user 1 (dB)** | **Frames lost** | **Remarks** |
|:------------------------|:---------------------|:----------------|:------------|
| SNR 10 dB, Walsh        |                      |                 |             |
| SNR −4 dB, Walsh        |                      |                 |             |
| User 1 at −20 dB, Walsh |                      |                 |             |
| User 1 at −20 dB, PN    |                      |                 |             |
| Echo −1 dB, RAKE        |                      |                 |             |
| Echo −1 dB, one path    |                      |                 |             |
| Jammer +6 dB            |                      |                 |             |

## Conclusion

In CDMA every user has the whole band all the time. Spreading each symbol over SF chips of its own code makes the signal SF times wider; despreading with the same code collects it again and spreads everything else, which gives a processing gain of 10 log~10~ SF (18 dB here): four users and a pilot worked down to an SNR of about −5 dB per chip, and a jammer as strong as the whole signal cost nothing. Walsh codes keep the users of one transmitter exactly apart, even 20 dB apart in power; random codes let them leak into each other, which is the near-far problem. The pilot gives the receiver the signal, its timing and frequency, and its phase reference. Multipath breaks the orthogonality, but a RAKE receiver turns the extra paths into gain. These are the ideas of cdmaOne and 3G; 4G and 5G moved to OFDMA (Experiments [33](exp33-lte-cell-detection-with-the-pss.md)–[39](exp39-5g-nr-mib-decoding-the-physical-broadcast-channel.md)), where a cyclic prefix handles multipath instead.
