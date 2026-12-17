# Experiment 16: Pulse Shaping and Eye Diagrams

!!! info "From the book"
    Part VI, Digital Communications. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To transmit a continuous stream of BPSK symbols over the air with different pulse shapes (square, sinc, raised cosine and root raised cosine), to observe intersymbol interference (ISI) at the receiver with eye diagrams, and to measure how the pulse shape, the roll-off factor, the receive filter, a band-limiting channel and a multipath echo affect the eye opening, the occupied bandwidth and the bit error rate.

## What you will learn

-   What intersymbol interference is, and how band-limiting filters and multipath delay spread cause it

-   The trade-off between symbol rate and bandwidth for square, sinc and raised cosine pulses

-   The Nyquist criterion for zero ISI, and why the sinc pulse needs the least bandwidth but cannot be used as it is

-   How the roll-off factor α of a raised cosine pulse sets the occupied bandwidth Rs(1 + α)

-   Why the raised cosine response is split into two root raised cosine filters, one at the transmitter and one at the receiver

-   How to read an eye diagram, and how the eye opening relates to ISI, noise margin and timing sensitivity

-   How truncating a pulse to a finite number of symbols brings back some ISI

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver (the Deep Radio<sup>®</sup> Source), with antennas or a cable and a 30–40 dB attenuator. **Software:** YESDR Studio with the Deep Radio<sup>®</sup> blocks and SciPy, and the two flowgraphs `ISI_TX.grc` and `ISI_RX.grc`. Each contains one Embedded Python block ([Experiment 2](exp02-custom-signal-processing-blocks-in-python.md)): the **Pulse-Shaped Symbol Generator** at the transmitter and the **Eye and ISI Analyzer** at the receiver. [Experiment 15](exp15-matched-filter-detection-of-bpsk-symbols.md) looked at a single symbol on its own; this experiment sends symbols back to back, which is where ISI appears.

## The flowgraphs

### Transmitter: ISI_TX

Figure 16.4 shows the transmitter. The **Pulse-Shaped Symbol Generator** produces a PRBS-9 sequence (the polynomial *x*^9^ + *x*^5^ + 1, which repeats every 511 bits) as ±1 symbols at the chosen symbol rate. It shapes them with the chosen pulse using a polyphase implementation of Equation (16.1): each output sample is the sum of only *L* pulse samples, one from each overlapping symbol. It then passes the signal through an **ISI channel emulator** made of a second-order Butterworth low-pass filter (the band limit) and a two-ray echo of adjustable gain and delay, and finally shifts it 250 kHz above the carrier, clear of the transmitter’s carrier leakage and the receiver’s DC spike. The **Deep Radio<sup>®</sup> Sink** transmits at 866 MHz. The emulated channel is transmitted over the air, so the receiver sees it exactly as it would see a real band-limited or multipath channel.

The signal occupies only about 10–20 kHz of the 2 MHz shown by the TX spectrum display, so changes of α are hard to see there. A second Embedded Python block, the **Pulse Shape Viewer**, therefore draws the chosen pulse itself on two **QT GUI Vector Sinks**: the pulse *p*(*t*) from −8 to +8 symbols together with the pulse after a filter matched to it, and its spectrum \|*P*(*f*)\| from −2*R*~s~ to +2*R*~s~, with red markers at the band edge (1 + α)*R*~s~/2. Both follow the Pulse shape, α and span controls while the flowgraph runs; the viewer does not change the transmitted signal.

![Transmitter flowgraph ISI_TX (block diagram)](images/exp16-fig1.webp)

*Figure 16.4: Transmitter flowgraph ISI_TX (block diagram)*

**Controls of ISI_TX**

| **Control**              | **Range (default)**       | **Meaning**                                                                                                                                      |
|:-------------------------|:--------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------|
| Pulse shape              | 5 choices (RRC)           | Square (NRZ), Sinc, Raised cosine, Root raised cosine, or Unmodulated carrier for the frequency offset measurement.                              |
| Symbol rate              | 5, 10, 20 kBd (10 kBd)    | 400, 200 or 100 samples per symbol at the transmitter.                                                                                           |
| Roll-off α               | 0.05–1 (0.35)             | Excess bandwidth of the RC and RRC pulses. Changes the pulse and its spectrum on the Pulse Shape Viewer at once. Set the same α at the receiver. |
| Pulse span               | 4–16 symbols (8)          | Length to which the sinc, RC and RRC pulses are truncated.                                                                                       |
| Band-limit filter cutoff | 0–30 kHz (0 = off)        | Cutoff of the second-order Butterworth low-pass channel filter.                                                                                  |
| Echo gain, echo delay    | 0–0.9, 0–3 symbols (0, 0) | A copy of the signal, scaled by the gain and delayed, is added: *x*(*t*) + *g x*(*t* − τ).                                                       |
| TX VGA gain              | 0–47 dB (20 dB)           | Transmit gain.                                                                                                                                   |

### Receiver: ISI_RX

Figure 16.5 shows the receiver. As in [Experiment 3](exp03-fundamental-signals-and-orthogonality-over-the-air.md), the **Deep Radio<sup>®</sup> Source** receives 1.92 MS/s at 866 MHz, and the **Frequency Xlating FIR Filter** shifts the signal down by 250 kHz plus the frequency offset correction, filters it and decimates it by 8 to 240 kS/s. The **Eye and ISI Analyzer** then does the processing described below. YESDR Studio has no eye-diagram display, so the analyzer outputs each sample as a complex point whose real part is its time within a two-symbol window (−1 to +1 symbol, with the sampling instant at 0) and whose imaginary part is its normalised I value. A **QT GUI Constellation Sink** plots these points, which draws the eye diagram. A **Decimating FIR Filter** reduces the analyzer output to 60 kS/s, so that the second spectrum display is zoomed to ±30 kHz around the signal, where the band edge (1 + α)*R*~s~/2 can be read directly.

![Receiver flowgraph ISI_RX (block diagram)](images/exp16-fig2.webp)

*Figure 16.5: Receiver flowgraph ISI_RX (block diagram)*

**Controls and readings of ISI_RX**

| **Control / reading**       | **Range (default)**     | **Meaning**                                                                                                                                                                         |
|:----------------------------|:------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Analysis                    | Offset or Eye (Eye)     | Frequency offset: with the unmodulated carrier transmitted, Reading 1 is the offset to add to the correction. Eye and ISI: the normal mode.                                         |
| Receive filter              | None, RRC, I&D (RRC)    | None; matched to the RRC pulse; or matched to the square pulse (integrate and dump over one symbol).                                                                                |
| Symbol rate, α, span        | as at the transmitter   | Must match the transmitter for the matched filter and the eye to be correct. The two flowgraphs are not linked: after changing α at the transmitter, change it at the receiver too. |
| Frequency offset correction | ±30 kHz (0)             | Removes the crystal offset between the two radios.                                                                                                                                  |
| Added noise SNR             | −15 to 60 dB (60 = off) | Noise added before the receive filter, relative to the signal power in 240 kHz.                                                                                                     |
| Reading 1                   | \%                      | Vertical eye opening.                                                                                                                                                               |
| Reading 2                   | dB                      | Symbol spread (ISI plus noise).                                                                                                                                                     |
| Reading 3                   | –                       | Bit error rate since the last change of a receiver control.                                                                                                                         |
| Reading 4                   | kHz                     | Bandwidth containing 99 % of the received power.                                                                                                                                    |
| Reading 5                   | Hz                      | Residual frequency offset tracked automatically (up to ±10 kHz).                                                                                                                    |

**Transmitting legally.** As in [Experiment 8](exp08-occupied-bandwidth-of-a-transmitted-signal.md), the 865–867 MHz band is licence-exempt in India for low-power short-range devices. Keep the transmit gain low, or connect the two radios by a cable with a 30–40 dB attenuator.

### How the receiver works, step by step

**Step 1 – Blocks of symbols.** The analyzer collects 200 symbols at a time (4800 samples at 10 kBd, 24 samples per symbol) and processes each block in turn.

**Step 2 – Occupied bandwidth.** It computes the spectrum of the block with a Hann window, averages it over blocks, and finds the frequencies below which 0.5 % and above which 0.5 % of the power lies. Their difference is the 99 % bandwidth, which can be compared with Equation (16.7).

**Step 3 – Noise and receive filter.** Optional complex Gaussian noise is added at the chosen SNR, and the block is passed through the receive filter. The filter keeps its last samples between blocks, so the stream is filtered without gaps.

**Step 4 – Frequency tracking.** BPSK symbols are ±1, so squaring the signal removes the data and leaves a spectral line at twice the residual frequency offset. Before the receive filter, the analyzer finds this line in an FFT of the squared block, halves its frequency and moves a numerically controlled oscillator half-way towards it in each block. The oscillator removes residual offsets of up to ±10 kHz, including slow drift of the crystals as the radios warm up, and its frequency is shown as Reading 5.

**Step 5 – Carrier phase.** Squaring the signal after the receive filter also gives a tone at twice the remaining carrier phase. The analyzer measures the phase of the squared signal every 10 symbols, unwraps it, halves it and interpolates it to every sample. This removes the carrier phase and any small offset left by the tracking loop. The 180° ambiguity this leaves does not matter for the eye or for the error check below.

**Step 6 – Symbol timing.** For each of the sps possible sampling offsets the analyzer computes the average power of the samples at that offset, smooths it over blocks and over a quarter of a symbol on each side, and chooses the offset with the largest power, which is where the eye is most open (the smoothing puts the sampling point in the middle of a flat-topped square pulse rather than at its edge). When the sampling point moves because of clock drift, the error check of Step 8 is restarted, since one symbol may be repeated or skipped. It counts the offset from the absolute sample index, so slow drift between the transmitter and receiver clocks is followed.

**Step 7 – Eye, opening and spread.** The samples at the chosen offset are the decision values *y*~k~. The analyzer normalises them by the mean of \|*y*~k~\|, forms the eye points and computes the eye opening and the symbol spread. Three extra points are interpolated between neighbouring samples, so that the 8192 points shown by the Constellation Sink draw continuous traces rather than separate dots.

**Step 8 – Bit errors without a reference.** The PRBS-9 bits obey *b*\[*n*\] = *b*\[*n* − 5\] $\oplus$ *b*\[*n* − 9\]. The analyzer checks this relation on the decided bits, so it needs no synchronisation with the transmitter. A check fails when an odd number of its three bits is wrong, so the fraction of failed checks *r* gives the bit error rate

$$r = \frac{1 - (1 - 2P_{b})^{3}}{2} \quad \Rightarrow \quad P_{b} = \frac{1 - (1 - 2r)^{1/3}}{2}\tag{16.11}$$ If more than half the checks fail, all the bits are inverted (the 180° ambiguity) and *r* is replaced by 1 − *r*.

## Procedure

### Part A: Set up the link

1.  Connect the radios by cable and attenuator, or place them a few metres apart with antennas. Open `ISI_TX.grc` and `ISI_RX.grc`, check that both use 866 MHz, and set the TX VGA gain to about 20 dB.

2.  Set the transmitter Pulse shape to **Unmodulated carrier** and the receiver Analysis to **Frequency offset**. Run both. Add Reading 1 to the **Frequency offset correction**, and repeat until Reading 1 is within about ±100 Hz.

3.  Set the Pulse shape to **Root raised cosine**, α = 0.35, span 8, 10 kBd, and the receiver Analysis to **Eye and ISI** with the receive filter **Matched to RRC** and the same α and span. The eye should be wide open and the bit error rate 0. Reading 5 should settle near 0 Hz and follow any slow drift.

4.  If the eye is a tangle of curves instead of an eye, check first that the **Symbol rate** is the same on both flowgraphs: the two flowgraphs run on different machines and their controls are not linked. Reading 4 is a quick check: with RRC and α = 0.35 it should be about 1.16*R*~s~ (11.6 kHz at 10 kBd); about 23 kHz or 5.8 kHz means the transmitter is at 20 or 5 kBd. Then check that the pulse, α and span match, that Reading 5 is well inside ±10 kHz (if not, repeat step 2), and that the signal is centred in the 240 kS/s spectrum.

5.  The flowgraph `ISI_LOOPBACK.grc` joins the same two Embedded Python blocks through a simulated channel (frequency offset, noise and the 2 to 1.92 MS/s rate change) with no radios. It shows what the eye should look like, and is useful for preparing the experiment. A message such as `[R82XX] PLL not locked!` from the Deep Radio<sup>®</sup> Receiver means that its tuner did not lock to the requested frequency; restart the receiver or tune a little away from 866 MHz on both radios.

### Part B: Pulse shapes, bandwidth and the eye

1.  Compare the transmitter spectra of the square, sinc, RC and RRC pulses at 10 kBd. For each, record the 99 % bandwidth (Reading 4) and compare with 2*R*~s~ for the square pulse’s main lobe, *R*~s~ for the sinc, and Equation (16.7) for RC and RRC.

2.  With the RRC pulse, set the receive filter to **None**. Capture the eye and record Readings 1 and 2. Then select **Matched to RRC** and record them again. Explain the difference using Figure 15.3.

3.  With no receive filter, transmit the RC pulse and then the sinc pulse. Both eyes should be open at the sampling instant. Compare how quickly each eye closes away from the centre.

4.  Transmit the square pulse with no receive filter and then with **Matched to square (I&D)**.

5.  With RRC at both ends, set α to 1.0, 0.5, 0.35, 0.2 and 0.1 (on both flowgraphs). For each value, sketch the pulse and its spectrum on the Pulse Shape Viewer and check that the band edge on the zoomed receiver spectrum is at (1 + α)*R*~s~/2. Record the 99 % bandwidth and the eye opening for each and plot the bandwidth against α. Then repeat α = 0.1 with spans of 4, 8 and 16 symbols.

6.  Change the symbol rate to 5 kBd and 20 kBd on both flowgraphs and check that the bandwidth scales with *R*~s~.

### Part C: ISI from the channel

1.  Transmit the square pulse, with the I&D receive filter. Lower the **Band-limit filter cutoff** from 30 kHz to 10, 6, 4 and 2 kHz. Record the eye opening and the bit error rate at each step, and note the cutoff (as a fraction of *R*~s~) at which bit errors appear without any added noise.

2.  Switch to RRC with the matched filter and the band limit off. Set the echo gain to 0.5 and the echo delay to 0, 0.25, 0.5, 0.75, 1, 1.5 and 2 symbols. Record the eye opening for each and plot it against the delay. Explain why short delays do little harm.

3.  With an echo of 0.5 at 1 symbol, compare the eye with Figure 16.6 and explain why it has four levels instead of two.

### Part D: ISI and noise

1.  Return to RRC at both ends with no channel impairments. Lower the **Added noise SNR** from 60 dB to −8, −10, −12 and −14 dB, waiting a few seconds at each step for the bit error rate to settle. Convert each SNR to *E*~s~/*N*~0~ with Equation (16.10) and plot the measured error rates against Equation (16.9).

2.  Repeat with the receive filter set to None, raising the SNR by about 13 dB so that the error rate is still measurable. How much more SNR does the receiver without a matched filter need for the same error rate?

3.  With the matched filter at an SNR of −8 dB, add an echo of 0.5 at 1 symbol. Explain the increase in the error rate with Equation (16.3).

## Conclusion

Symbols sent back to back interfere with one another unless the overall pulse passes through zero at every other sampling instant. The sinc pulse achieves this in the minimum, Nyquist bandwidth of *R*~s~/2, but it is impractical; the raised cosine pulse trades a fraction α of extra bandwidth for fast-decaying tails, and splitting it into transmit and receive root raised cosine filters gives zero ISI together with matched filtering. Over the air, the eye diagram showed the ISI of an unmatched RRC pulse disappear with the matched filter, the bandwidth grow as *R*~s~(1 + α), and band-limited and multipath channels close the eye when their impulse response is comparable to the symbol period.
