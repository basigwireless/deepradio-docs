# Experiment 3: Fundamental Signals and Orthogonality over the Air

!!! info "From the book"
    Part III, Signal Fundamentals. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To transmit the fundamental signals of signal processing (the impulse, step, rectangular pulse, cosine, complex exponential and noise) over the air with the Deep Radio<sup>®</sup> Transmitter, to observe their time and frequency pictures at the receiver, and to show that orthogonal signals sent together in the same band can be separated exactly by inner products: two tones on a frequency grid of 1/*T*, and two signals sharing one carrier on the I and Q branches.

## What you will learn

-   The fundamental signals, their spectra, and why a real cosine has two spectral lines while a complex exponential has one

-   What the inner product of two signals is, and how it measures how much of one signal is contained in another

-   What it means for two signals to be orthogonal, and how an orthonormal set of signals forms a basis

-   Why two tones are orthogonal over a window *T* when their frequency difference is a whole multiple of 1/*T*, the property behind the FFT and OFDM

-   Why cos and sin at the same frequency are orthogonal, so that two signals can share one carrier on the I and Q branches

-   How a phase or frequency error at the receiver destroys orthogonality and causes crosstalk, and how a pilot removes it

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver (the Deep Radio<sup>®</sup> Source), with antennas or a cable and a 30–40 dB attenuator. **Software:** YESDR Studio with the Deep Radio<sup>®</sup> blocks, and the two flowgraphs `FSO_TX.grc` and `FSO_RX.grc`. Each contains one Embedded Python block ([Experiment 2](exp02-custom-signal-processing-blocks-in-python.md)): the **Fundamental Signal Generator** at the transmitter and the **Orthogonality Analyzer** at the receiver.

## The flowgraphs

### Transmitter: FSO_TX

Figure 3.5 shows the transmitter. The **Fundamental Signal Generator** (Embedded Python block) computes the chosen signal at 2 MS/s. It has two outputs: output 0 is the signal shifted up by 250 kHz, so that it is clear of the transmitter’s carrier leakage and the receiver’s DC spike, and output 1 is the same signal before the shift, for the displays. A **Multiply Const** of 0.9 keeps the peaks below full scale, and the **Deep Radio<sup>®</sup> Sink** transmits at 866 MHz. The **QT GUI Frequency Sink** and **Time Sink** show the baseband signal as it was generated.

![Transmitter flowgraph FSO_TX (block diagram)](images/exp03-fig1.webp)

*Figure 3.5: Transmitter flowgraph FSO_TX (block diagram)*

**Signals of the Fundamental Signal Generator**

| **Signal**          | **Baseband x(t)**                                        | **Expected spectrum**                                          |
|:--------------------|:---------------------------------------------------------|:---------------------------------------------------------------|
| Complex exponential | *a*~1~e^*j*2π*f*~1~*t*^                                  | One line at +*f*~1~                                            |
| Cosine (real)       | *a*~1~cos(2π*f*~1~*t*)                                   | Two lines at ±*f*~1~, each 6 dB below a complex tone           |
| Rectangular pulses  | *a*~1~ for 0.2 ms of every 1 ms                          | Lines every 1 kHz under a sinc envelope with nulls every 5 kHz |
| Impulse train       | *a*~1~ in one sample of every 1 ms                       | Lines every 1 kHz of equal height (flat envelope)              |
| Unit step           | *a*~1~ from the moment it is selected                    | One line at 0 Hz                                               |
| Gaussian noise      | complex white noise, rms *a*~1~                          | Flat across the whole band                                     |
| Two tones (Part B)  | *a*~1~e^*j*2π*f*~1~*t*^ + *a*~2~e^*j*2π(*f*~1~+Δ*f*)*t*^ | Two lines Δ*f* apart                                           |
| I and Q (Part C)    | Equation (3.11) with *P* = 0.25                          | Pilot at 0 Hz and two lines at ±*f*~1~                         |

**Controls of FSO_TX**

| **Control**               | **Range (default)** | **Meaning**                                                                      |
|:--------------------------|:--------------------|:---------------------------------------------------------------------------------|
| Signal                    | 8 choices           | The signal to transmit (table above).                                            |
| Tone frequency f1         | 1–20 kHz (5 kHz)    | Frequency of the tone, cosine and tone 1; also the I/Q tone of Part C.           |
| Tone spacing df           | 0.25–5 kHz (1 kHz)  | Spacing of tone 2 above tone 1 (Part B).                                         |
| Amplitude a1, a2          | 0–0.5 (0.4)         | Amplitudes of tone 1 and tone 2; a1 is also the amplitude of the Part A signals. |
| I and Q amplitudes aI, aQ | 0–0.4 (0.30, 0.15)  | Amplitudes of the I and Q tones of Part C.                                       |
| TX VGA gain               | 0–47 dB (20 dB)     | Transmit gain.                                                                   |

### Receiver: FSO_RX

Figure 3.6 shows the receiver. The **Deep Radio<sup>®</sup> Source** receives 1.92 MS/s at 866 MHz (the Deep Radio<sup>®</sup> Receiver accepts only certain rates, such as 1.92 and 2.048 MS/s, but not 2 MS/s); a raw **Frequency Sink** shows the whole 1.92 MHz band, with the signal 250 kHz above the centre and the DC spike at the centre. The **Frequency Xlating FIR Filter** shifts the signal down by 250 kHz plus the frequency offset correction, low-pass filters it to 60 kHz and decimates by 8 to 240 kS/s. The **Orthogonality Analyzer** (Embedded Python block) then does the analysis chosen by the Analysis control, passes the signal to a Time Sink and a Frequency Sink, and puts four readings on a **Number Sink**.

![Receiver flowgraph FSO_RX (block diagram)](images/exp03-fig2.webp)

*Figure 3.6: Receiver flowgraph FSO_RX (block diagram)*

**Controls of FSO_RX**

| **Control**                   | **Range (default)**   | **Meaning**                                                                   |
|:------------------------------|:----------------------|:------------------------------------------------------------------------------|
| Analysis                      | Part A, B or C        | Selects what the analyzer computes (table below).                             |
| Correlation window T          | 0.5, 1 or 2 ms (1 ms) | Length of the inner products; the orthogonal tone spacing is 1/T.             |
| Frequency offset correction   | ±30 kHz (0)           | Removes the crystal offset between the two radios.                            |
| Tone frequency f1, spacing df | as at the transmitter | Frequencies of the reference tones; set them equal to the transmitter values. |
| Phase error θ                 | ±180° (0°)            | Extra rotation added after the pilot phase correction (Part C).               |
| RX gain                       | 0–49.6 dB (30 dB)     | Receive gain; avoid clipping.                                                 |

**Readings of the Number Sink**

| **Reading** | **Part A**                        | **Part B**                 | **Part C**              |
|:------------|:----------------------------------|:---------------------------|:------------------------|
| 1           | Peak frequency (Hz)               | \|*c*~1~\|                 | Recovered *a*~I~        |
| 2           | Peak − f1: offset to correct (Hz) | \|*c*~2~\|                 | Recovered *a*~Q~        |
| 3           | –                                 | Δ*fT* (cycles)             | Residual offset δ (Hz)  |
| 4           | –                                 | \|*c*~2~\|/\|*c*~1~\| (dB) | Phase error θ (degrees) |

**Transmitting legally.** As in [Experiment 8](exp08-occupied-bandwidth-of-a-transmitted-signal.md), the 865–867 MHz band is licence-exempt in India for low-power short-range devices. Keep the transmit gain low, or connect the two radios by a cable with a 30–40 dB attenuator.

### How the receiver works, step by step

**Step 1 – Capture (Deep Radio<sup>®</sup> Source).** The source delivers complex samples at 1.92 MS/s covering 865.04–866.96 MHz. The test signal sits 250 kHz above the centre, plus the crystal offset between the radios.

**Step 2 – Shift, filter and decimate (Frequency Xlating FIR Filter).** The filter multiplies by e^−*j*2π(250\ kHz\ +\ correction)*t*^, which brings the test signal to 0 Hz, keeps ±60 kHz and outputs one sample in eight. The analysis rate is *f*~s~ = 240 kS/s, so a 1 ms window holds *N* = 240 samples.

**Step 3 – Part A, spectrum peak.** The analyzer takes an FFT of 8192 samples (a resolution of 29 Hz) with a Hann window and finds the highest bin, refined by fitting a parabola through it and its neighbours. With the complex exponential transmitted, the peak should be at *f*~1~; the difference is the frequency offset still to be corrected.

**Step 4 – Part B, inner products.** For each window of *N* samples the analyzer computes *c*~1~ and *c*~2~ with Equation (3.10). The sample index *n* counts on from window to window, so the reference tones are continuous.

**Step 5 – Part C, pilot correction and I/Q separation.** For each window the analyzer finds the pilot *m* (Equation 3.13), updates the residual offset δ (Equation 3.14, smoothed), and rotates the window by the pilot phase, the phase drift 2πδ*t* and the extra phase error θ. It then removes the pilot and correlates the real part (I) and the imaginary part (Q) with the tone at *f*~1~. The scale factor *P*/\|*m*\| turns the results into transmit units.

The core of the analyzer is short. The full block is in `FSO_RX.grc`:

```python
def _inner(self, x, f, n):
    """<x, exp(j2 pi f n/fs)> / N : the amplitude of that tone in x."""
    return np.mean(x * np.exp(-2j * np.pi * f * n / self.fs))

def _iq(self, x, n):
    N = len(x)
    m = np.mean(x)               # pilot: the tones have zero mean over Twin
    if self._m_prev is not None:
        step = np.angle(m * np.conj(self._m_prev)) / (2 * np.pi * self.Twin)
        self._dfo = 0.8 * self._dfo + 0.2 * step
    self._m_prev = m
    mid = (N - 1) / 2.0
    phi = np.angle(m) + 2 * np.pi * self._dfo * (np.arange(N) - mid) / self.fs
    theta = np.deg2rad(self.theta_deg)
    y = x * np.exp(-1j * (phi + theta))        # pilot now on the real axis
    y = y - np.mean(y)                          # remove the pilot
    g = self.pilot_tx / max(abs(m), 1e-12)      # scale to transmit units
    e = np.exp(-2j * np.pi * self.f1 * n / self.fs)
    aI = 2 * abs(np.mean(y.real * e)) * g
    aQ = 2 * abs(np.mean(y.imag * e)) * g
```

The factor 2 in the last two lines appears because a real cosine of amplitude *a* puts only *a*/2 into the line at +*f*~1~ (Equation 3.1).

## Procedure

### Part A: Fundamental signals over the air

1.  Connect the radios by cable and attenuator, or place them a few metres apart with antennas. Open `FSO_TX.grc` and `FSO_RX.grc`. Check that both use 866 MHz, and set the TX VGA gain to about 20 dB.

2.  Run the receiver, then the transmitter. Set the transmitter Signal to **Complex exponential** with f1 = 5 kHz, and the receiver Analysis to **Part A**.

3.  On the receiver’s raw spectrum, find the tone about 255 kHz above the centre and the DC spike at the centre. Read the Number Sink: Reading 2 is the frequency offset. Add it to the **Frequency offset correction** and repeat until Reading 2 is within ±20 Hz. Note the final correction; it is needed in Parts B and C.

4.  Step the transmitter through the signals in the order of the table: complex exponential, cosine, rectangular pulses, impulse train, unit step and Gaussian noise. For each, sketch or capture the receiver’s Time Sink and the 240 kS/s Frequency Sink, and compare them with Figure 3.1 and the expected spectra in the table.

5.  With the cosine, confirm that there are two lines at ±5 kHz, each about 6 dB below the single line of the complex exponential. Change f1 and watch both lines move in opposite directions.

6.  With the rectangular pulses, measure the line spacing and the frequency of the first null of the envelope. Relate them to the 1 ms period and the 0.2 ms pulse width.

### Part B: Orthogonality of two tones

1.  Keep the frequency correction from Part A. Set the transmitter Signal to **Two tones** with f1 = 5 kHz, df = 1 kHz and a1 = a2 = 0.4. Set the receiver Analysis to **Part B**, the window T to 1 ms, and f1 and df to the same values as the transmitter.

2.  Check that the receiver spectrum shows two lines 1 kHz apart and that Readings 1 and 2 are nearly equal.

3.  Set a1 = 0. Reading 1 should drop to the noise floor while Reading 2 stays the same. Record Reading 4, the isolation in decibels.

4.  Keeping a1 = 0, change df on both flowgraphs in steps of 250 Hz from 250 Hz to 4 kHz. For each value record Readings 3 and 4, and compute the leakage \|*c*~1~\|/\|*c*~2~\|. Plot the leakage against Δ*fT* and compare with Figure 2.3.

5.  Set df = 1 kHz on both and change the receiver window T to 0.5 ms and then 2 ms. Explain why 1 kHz spacing is orthogonal for T = 1 ms and 2 ms, but not for T = 0.5 ms.

6.  Set df = 1 kHz and T = 1 ms, and move the Frequency offset correction 100 Hz, then 300 Hz, away from the correct value. Record the leakage and the drop in Reading 2.

### Part C: Two signals on one carrier

1.  Restore the frequency correction. Set the transmitter Signal to **I and Q** with f1 = 5 kHz, aI = 0.30 and aQ = 0.15. Set the receiver Analysis to **Part C**, T = 1 ms and θ = 0°.

2.  Check that Reading 3, the residual offset, is within a few tens of hertz. The Time Sink shows the recovered I (real) and Q (imag) tones; Readings 1 and 2 should be close to 0.30 and 0.15.

3.  Change aI and aQ at the transmitter, including setting one of them to 0. Each reading should follow only its own control, even though both tones are at the same frequency.

4.  Move the receiver phase error θ from 0° to 180° in steps of 15°. Record Readings 1 and 2 and plot them against θ together with Equation (3.12), as in Figure 2.4. Note the angle at which the Q reading vanishes and the angle at which I and Q swap.

5.  Set θ = 0 and move the Frequency offset correction 200 Hz and then 800 Hz away from the correct value. Watch Reading 3 and the readings of aI and aQ, and explain why the pilot tracking works for the first offset but not the second.

## Conclusion

The fundamental signals were transmitted over the air, and their received spectra matched the theory: one line for a complex exponential, two for a cosine, a sinc envelope for rectangular pulses and a flat spectrum for impulses and noise. Inner products over a window *T* separated two tones exactly when their spacing was a whole multiple of 1/*T*, and two signals sharing one carrier at the same frequency were separated on the I and Q branches once the pilot had removed the carrier phase. A phase error or a frequency offset at the receiver broke the orthogonality and caused crosstalk. These ideas underlie the FFT ([Experiment 4](exp04-sampling-rate-bandwidth-and-frequency-resolution.md)), the matched filter ([Experiment 15](exp15-matched-filter-detection-of-bpsk-symbols.md)), QPSK ([Experiment 17](exp17-qpsk-link-synchronisation-and-ber-measurement.md)) and OFDM ([Experiment 23](exp23-ofdm-fundamentals-subcarriers-ifft-and-cyclic-prefix.md)).
