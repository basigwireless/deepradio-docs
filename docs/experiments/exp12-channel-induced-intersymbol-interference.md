# Experiment 12: Channel-Induced Intersymbol Interference

!!! info "From the book"
    Part IV, Channel Modeling. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To transmit single rectangular pulses and pairs of pulses sent one after the other over the air, with adjustable pulse width, gap and repetition time, through an emulated channel (a band-limiting filter and a multipath echo), and to observe and measure at the receiver how the channel spreads each pulse in time, slows its edges and makes neighbouring pulses interfere with one another.

## What you will learn

-   Why a channel of limited bandwidth spreads a pulse in time, and how the rise time depends on the bandwidth

-   Why a pulse that is too short for the channel never reaches its full amplitude

-   How the tail of one pulse falls on the next one (intersymbol interference, ISI), and when two pulses merge into one

-   Why pulses of the same sign merge, while pulses of opposite sign partly cancel

-   How a multipath echo places a delayed copy of a pulse in the time slot of the next pulse

-   How the pulse width, the gap and the channel together set the fastest rate at which pulses can be sent

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver (the Deep Radio<sup>®</sup> Source), with antennas or a cable and a 30–40 dB attenuator. **Software:** YESDR Studio with the Deep Radio<sup>®</sup> blocks and SciPy, and the flowgraphs `PULSE_TX.grc` and `PULSE_RX.grc`. Each contains one Embedded Python block ([Experiment 2](exp02-custom-signal-processing-blocks-in-python.md)): the **Pulse Pattern Generator** at the transmitter and the **Pulse Timing Analyzer** at the receiver. This experiment looks at one or two pulses at a time; [Experiment 16](exp16-pulse-shaping-and-eye-diagrams.md) continues with long streams of symbols, pulse shaping and eye diagrams.

## The flowgraphs

### Transmitter: PULSE_TX

Figure 12.3 shows the transmitter. The **Pulse Pattern Generator** produces one rectangular pulse, or two pulses one after the other, at the start of every repetition period. It passes them through a **channel emulator** made of a second-order Butterworth low-pass filter (the band limit) and a two-ray echo, both as in [Experiment 16](exp16-pulse-shaping-and-eye-diagrams.md), and shifts the result 250 kHz above the carrier, clear of the transmitter’s carrier leakage and the receiver’s DC spike. The **Deep Radio<sup>®</sup> Sink** transmits it at 866 MHz. A **QT GUI Time Sink**, triggered on the rising edge, shows the pulses before the channel and after it, at their true amplitude.

![Transmitter flowgraph PULSE_TX (block diagram)](images/exp12-fig1.webp)

*Figure 12.3: Transmitter flowgraph PULSE_TX (block diagram)*

**Controls of PULSE_TX**

| **Control**                | **Range (default)**      | **Meaning**                                                                                                                            |
|:---------------------------|:-------------------------|:---------------------------------------------------------------------------------------------------------------------------------------|
| Pattern                    | 4 choices (single pulse) | Single pulse; two pulses of the same sign (+1, +1); two pulses of opposite sign (+1, −1); or an unmodulated carrier to check the link. |
| Pulse width                | 20–500 µs (100 µs)       | Width *W* of each pulse.                                                                                                               |
| Gap between the two pulses | 0–200 µs (0)             | Time *G* from the end of the first pulse to the start of the second.                                                                   |
| Repeat every               | 2, 5, 10 ms (5 ms)       | Time from one pulse (or pair) to the next. The long quiet time lets every burst be seen on its own.                                    |
| Channel band limit         | 0–50 kHz (0 = off)       | Cutoff *f*~c~ of the second-order Butterworth low-pass channel filter.                                                                 |
| Channel echo gain, delay   | 0–0.9, 0–500 µs (0, 0)   | A copy of the signal, scaled by *g* and delayed by τ, is added (Equation 12.6).                                                        |
| TX VGA gain                | 0–47 dB (20 dB)          | Transmit gain.                                                                                                                         |

### Receiver: PULSE_RX

Figure 12.4 shows the receiver. The **Deep Radio<sup>®</sup> Source** receives 1.92 MS/s at 866 MHz, and the **Frequency Xlating FIR Filter** shifts the pulses down by 250 kHz, low-pass filters them at 150 kHz and decimates by 4 to 480 kS/s (2.08 µs per sample). The filter is deliberately wide, so that the receiver itself adds a rise time of only about 4.5 µs. The **Pulse Timing Analyzer** works on the envelope \|*r*\|, the magnitude of the complex signal, so the frequency offset between the two radios ([Experiment 3](exp03-fundamental-signals-and-orthogonality-over-the-air.md)) does not affect it and needs no correction. It waits until the envelope rises through 50 % of the peak after at least 1 ms of quiet, which marks the start of a burst, cuts a frame of 1024 samples (2.1 ms) starting 150 µs before that edge, normalises it to its peak and measures it. A **QT GUI Vector Sink** shows each frame, so that successive bursts are drawn on top of one another, aligned on their first edge, with the 50 % level as a red line.

![Receiver flowgraph PULSE_RX (block diagram)](images/exp12-fig2.webp)

*Figure 12.4: Receiver flowgraph PULSE_RX (block diagram)*

**Readings of PULSE_RX**

| **Reading**                         | **Meaning**                                                                                                                                          |
|:------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------|
| 1: Width of the first pulse at 50 % | Time between the 50 % crossings of the rising and falling edges of the first pulse (µs).                                                             |
| 2: Rise time 10–90 %                | Time for the first edge to rise from 10 % to 90 % of the peak (µs).                                                                                  |
| 3: Burst length at 50 %             | From the first rising 50 % crossing to the last falling one: the whole pulse or pair, including any echo above half the peak (µs).                   |
| 4: Separate pulses seen             | Number of separate pulses: the envelope must fall below 45 % and rise above 55 % again between two pulses. Two pulses that have merged count as one. |
| 5: Level one width after the burst  | Envelope one pulse width after the burst ends, in % of the peak: what would fall on a pulse sent right after it.                                     |

**Transmitting legally.** As in [Experiment 3](exp03-fundamental-signals-and-orthogonality-over-the-air.md), use a cable with a 30–40 dB attenuator or the lowest TX VGA gain that gives a clean envelope, and stay in the 865–867 MHz band.

## Procedure

### Part A: Set up the link

1.  Connect the transmitter and receiver with a cable and attenuator (or antennas a few metres apart). Open `PULSE_TX.grc` on the transmitter computer and `PULSE_RX.grc` on the receiver computer, and run both.

2.  Select **Single pulse**, 100 µs, repeat every 5 ms, with the channel off (band limit 0, echo gain 0). Adjust the RX gain until the envelope is clean and well above the noise, without clipping.

3.  The receiver should show a rectangular pulse about 100 µs wide (Reading 1 ≈ 100 µs, Reading 2 ≈ 4–5 µs). Record both: the rise time is that of the receiver’s own filters, the reference for the rest of the experiment.

### Part B: A single pulse through a band-limited channel

1.  Select a 500 µs pulse, so that it always reaches full amplitude. Set the channel band limit to 40, 20, 10, 5, 3 and 2 kHz. For each, record the rise time (Reading 2) and sketch the received pulse.

2.  Plot the rise time against 1/*f*~c~ and compare with Equation (12.3).

3.  Return to a 100 µs pulse and repeat for 20, 10, 5 and 2 kHz. On the transmitter display, note the peak amplitude after the channel. At which cutoff does the pulse stop reaching full amplitude? Compare with Equation (12.4).

### Part C: Pulse width

1.  Set the band limit to 5 kHz. Select pulse widths of 500, 200, 100, 50 and 20 µs. For each, record the width (Reading 1) and the peak amplitude on the transmitter display.

2.  Which widths keep a flat top? Explain why the measured width of the 20 µs pulse is much longer than 20 µs.

3.  Switch the channel off and confirm that all widths are now measured correctly.

### Part D: Two pulses one after the other

1.  Select **Two pulses, same sign**, 100 µs, gap 50 µs, channel off. The receiver should show two separate pulses (Reading 4 = 2) and a burst length of 250 µs (Reading 3).

2.  Lower the band limit from 20 kHz in steps until Reading 4 changes to 1. Record the cutoff at which the two pulses merge, and sketch the envelope just before and just after.

3.  Repeat for gaps of 0, 25, 100 and 200 µs. How does the cutoff at which the pulses merge depend on the gap?

4.  Select **Two pulses, opposite sign**, gap 0, and lower the band limit to 10, 5 and 2 kHz. Observe the dip between the pulses and the height of the second pulse on the transmitter display. Explain why the receiver’s envelope dips to zero between the pulses even though the second pulse is negative.

### Part E: Multipath echo

1.  Select a single 100 µs pulse, band limit off, echo gain 0.6. Set the echo delay to 50, 100, 150 and 300 µs. For each, sketch the envelope and record Readings 3 and 4.

2.  For which delays does the echo change the pulse itself, and for which does it appear as a separate pulse?

3.  Select two pulses of the same sign, 100 µs, gap 100 µs, and set the echo delay to 200 µs. Where does the echo of the first pulse fall? What would happen to the second pulse if it carried data?

### Part F: Repetition time

1.  With a single 100 µs pulse and a 2 kHz band limit, change **Repeat every** to 10, 5 and 2 ms and check that the received pulse does not change. Why does the tail of one burst not reach the next at these repetition times?

2.  Estimate the shortest repetition time for which the 2 kHz channel would leave less than 1 % of one pulse in the next one, from the length of the tail on the transmitter display.

## Conclusion

Single rectangular pulses and pairs of pulses were sent over the air through an emulated channel. A channel of bandwidth *f*~c~ slowed the edges of every pulse to a rise time of about 0.34/*f*~c~ and spread it in time; pulses shorter than about twice the rise time did not reach full amplitude. Two pulses sent one after the other interfered: pulses of the same sign merged into one when the bandwidth was too small for the gap between them, and pulses of opposite sign cancelled in part. A multipath echo longer than the pulse placed a copy of it in the time slot of the next pulse. These are the two causes of intersymbol interference, band-limiting and delay spread, seen one pulse at a time; [Experiment 16](exp16-pulse-shaping-and-eye-diagrams.md) studies their effect on a continuous stream of data.
