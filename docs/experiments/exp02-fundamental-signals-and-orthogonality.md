# Experiment 2: Fundamental Signals and Orthogonality

## Aim

To transmit the fundamental signals of signal processing (the impulse, step, rectangular pulse, cosine, complex exponential and noise) over the air with the Deep Radio<sup>®</sup> Transmitter, to observe their time and frequency pictures at the receiver, and to show that orthogonal signals sent together in the same band can be separated exactly by inner products: two tones on a frequency grid of 1/*T*, and two signals sharing one carrier on the I and Q branches.

## What you will learn

-   The fundamental signals, their spectra, and why a real cosine has two spectral lines while a complex exponential has one

-   What the inner product of two signals is, and how it measures how much of one signal is contained in another

-   What it means for two signals to be orthogonal, and how an orthonormal set of signals forms a basis

-   Why two tones are orthogonal over a window *T* when their frequency difference is a whole multiple of 1/*T*, the property behind the FFT and OFDM

-   Why cos and sin at the same frequency are orthogonal, so that two signals can share one carrier on the I and Q branches

-   How a phase or frequency error at the receiver destroys orthogonality and causes crosstalk, and how a pilot removes it

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and a receiving SDR (the Deep Radio<sup>®</sup> Source), with antennas or a cable and a 30–40 dB attenuator. **Software:** Deep Radio<sup>®</sup> Forge with the Deep Radio<sup>®</sup> blocks, and the two flowgraphs `FSO_TX.grc` and `FSO_RX.grc`. Each contains one Embedded Python block ([Experiment 1](exp01-using-the-embedded-python-block-in-deep-radio-forge.md)): the **Fundamental Signal Generator** at the transmitter and the **Orthogonality Analyzer** at the receiver.

## Procedure

### Part A: Fundamental signals over the air

1.  Connect the radios by cable and attenuator, or place them a few metres apart with antennas. Open `FSO_TX.grc` and `FSO_RX.grc`. Check that both use 866 MHz, and set the TX VGA gain to about 20 dB.

2.  Run the receiver, then the transmitter. Set the transmitter Signal to **Complex exponential** with f1 = 5 kHz, and the receiver Analysis to **Part A**.

3.  On the receiver’s raw spectrum, find the tone about 255 kHz above the centre and the DC spike at the centre. Read the Number Sink: Reading 2 is the frequency offset. Add it to the **Frequency offset correction** and repeat until Reading 2 is within ±20 Hz. Note the final correction; it is needed in Parts B and C.

4.  Step the transmitter through the signals in the order of the table: complex exponential, cosine, rectangular pulses, impulse train, unit step and Gaussian noise. For each, sketch or capture the receiver’s Time Sink and the 240 kS/s Frequency Sink, and compare them with Figure 2.1 in the book and the expected spectra in the table.

5.  With the cosine, confirm that there are two lines at ±5 kHz, each about 6 dB below the single line of the complex exponential. Change f1 and watch both lines move in opposite directions.

6.  With the rectangular pulses, measure the line spacing and the frequency of the first null of the envelope. Relate them to the 1 ms period and the 0.2 ms pulse width.

### Part B: Orthogonality of two tones

1.  Keep the frequency correction from Part A. Set the transmitter Signal to **Two tones** with f1 = 5 kHz, df = 1 kHz and a1 = a2 = 0.4. Set the receiver Analysis to **Part B**, the window T to 1 ms, and f1 and df to the same values as the transmitter.

2.  Check that the receiver spectrum shows two lines 1 kHz apart and that Readings 1 and 2 are nearly equal.

3.  Set a1 = 0. Reading 1 should drop to the noise floor while Reading 2 stays the same. Record Reading 4, the isolation in decibels.

4.  Keeping a1 = 0, change df on both flowgraphs in steps of 250 Hz from 250 Hz to 4 kHz. For each value record Readings 3 and 4, and compute the leakage \|*c*~1~\|/\|*c*~2~\|. Plot the leakage against Δ*fT* and compare with Figure 2.3 in the book.

5.  Set df = 1 kHz on both and change the receiver window T to 0.5 ms and then 2 ms. Explain why 1 kHz spacing is orthogonal for T = 1 ms and 2 ms, but not for T = 0.5 ms.

6.  Set df = 1 kHz and T = 1 ms, and move the Frequency offset correction 100 Hz, then 300 Hz, away from the correct value. Record the leakage and the drop in Reading 2.

### Part C: Two signals on one carrier

1.  Restore the frequency correction. Set the transmitter Signal to **I and Q** with f1 = 5 kHz, aI = 0.30 and aQ = 0.15. Set the receiver Analysis to **Part C**, T = 1 ms and θ = 0°.

2.  Check that Reading 3, the residual offset, is within a few tens of hertz. The Time Sink shows the recovered I (real) and Q (imag) tones; Readings 1 and 2 should be close to 0.30 and 0.15.

3.  Change aI and aQ at the transmitter, including setting one of them to 0. Each reading should follow only its own control, even though both tones are at the same frequency.

4.  Move the receiver phase error θ from 0° to 180° in steps of 15°. Record Readings 1 and 2 and plot them against θ together with Equation (2.12) in the book, as in Figure 2.4 in the book. Note the angle at which the Q reading vanishes and the angle at which I and Q swap.

5.  Set θ = 0 and move the Frequency offset correction 200 Hz and then 800 Hz away from the correct value. Watch Reading 3 and the readings of aI and aQ, and explain why the pilot tracking works for the first offset but not the second.

## Conclusion

The fundamental signals were transmitted over the air, and their received spectra matched the theory: one line for a complex exponential, two for a cosine, a sinc envelope for rectangular pulses and a flat spectrum for impulses and noise. Inner products over a window *T* separated two tones exactly when their spacing was a whole multiple of 1/*T*, and two signals sharing one carrier at the same frequency were separated on the I and Q branches once the pilot had removed the carrier phase. A phase error or a frequency offset at the receiver broke the orthogonality and caused crosstalk. These ideas underlie the FFT ([Experiment 3](exp03-sampling-rate-and-bandwidth-analysis.md)), the matched filter ([Experiment 17](exp17-matched-filtering-and-detection-of-a-bpsk-symbol.md)), QPSK ([Experiment 18](exp18-matched-filtering-and-detection-of-a-qpsk-symbol.md)) and OFDM ([Experiment 23](exp23-ofdm-transmission-and-spectrum-analysis.md)).
