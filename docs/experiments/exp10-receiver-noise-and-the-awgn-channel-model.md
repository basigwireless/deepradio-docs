# Experiment 10: Receiver Noise and the AWGN Channel Model

!!! info "From the book"
    Part IV, Channel Modeling. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To observe the noise of the Deep Radio<sup>®</sup> Receiver with no signal present, using the AWGN_RX flowgraph in YESDR Studio, and to verify the properties of the additive white Gaussian noise (AWGN) channel model: a Gaussian amplitude distribution, a flat power spectrum, an autocorrelation that is zero for every non-zero time offset, and noise that simply adds to a signal.

## What you will learn

-   What the AWGN channel model is, and why it is the starting point for the analysis of communication systems

-   The four properties of AWGN: additive, independent of the signal, white and Gaussian

-   How to compare the measured probability density function (PDF) of noise samples with the Gaussian PDF, and how the kurtosis summarises the comparison in one number

-   How to read the power spectrum and the autocorrelation of noise, and the noise power in dBFS

-   Why the noise of a real receiver is close to, but not exactly, white and Gaussian

**Hardware:** the Deep Radio<sup>®</sup> Receiver. The antenna can be removed, or the receiver tuned to a frequency with no transmission, so that only the receiver’s own noise is captured. **Software:** YESDR Studio.

## The flowgraph

The flowgraph is in the `flowgraphs` folder of the course files as `AWGN_RX.grc` (Deep Radio<sup>®</sup> Receiver). It carries the YESDR Studio banner.

**Step 1 – Capture (Deep Radio<sup>®</sup> Source).** The Deep Radio<sup>®</sup> Receiver delivers IQ samples at 1.92 MS/s at the chosen centre frequency and gain (400 MHz and 0 dB by default).

**Step 2 – Optional test signals (Multiply Const, Signal Source, Noise Source, Add).** Three signals are added, which is Equation (10.1): the receiver samples (which can be switched off), a complex test tone *x*(*t*) of chosen amplitude and frequency, and ideal complex Gaussian noise generated in software with a chosen σ per component. Both test signals are off by default. The tone shows what happens when a signal is added to the noise; the simulated noise is a reference that follows the AWGN model exactly.

**Step 3 – Noise Analyzer.** This Embedded Python block takes the last 65 536 samples every 0.25 s and computes the PDF of the standardised I (or Q) amplitude, the Gaussian PDF of Equation (10.4) on the same axis, the normalised autocorrelation *R*(*k*)/*R*(0) for lags of −50 to +50 samples (Equation 10.3), and six statistics: the mean, σ, the noise power in dBFS (Equation 10.7), ρ~IQ~ (Equation 10.6), the excess kurtosis (Equation 10.5) and the percentage of samples clipped at full scale. The core of the analysis is:

```python
x = z.real if component == 0 else z.imag    # I or Q
mu, sd = x.mean(), x.std()
xc = x - mu
r0 = np.dot(xc, xc)
ac = [np.dot(xc[:len(xc)-k], xc[k:]) / r0
      for k in range(51)]                   # R(k)/R(0), Eq. (10.3)
kurt = np.mean(xc**4) / sd**4 - 3           # Eq. (10.5)
rho = np.corrcoef(z.real, z.imag)[0, 1]     # Eq. (10.6)
p = 10*np.log10(np.mean(abs(z)**2))         # Eq. (10.7), dBFS
```

**Step 4 – Displays.** All displays have fixed scales, so that changes are easy to compare:

-   a **Number Sink** with the six statistics;

-   a **Time Sink** with 1.3 ms of the I and Q samples, from −1 to +1 (full scale);

-   a **Vector Sink** with the measured and the Gaussian PDF, against (*x* − µ)/σ from −5 to +5;

-   a **Vector Sink** with the autocorrelation for lags of −50 to +50 samples (0.52 µs each);

-   a **Frequency Sink** with the average power spectrum over the 1.92 MHz window, averaged over many FFTs so that the random fluctuations of a single spectrum are smoothed out.

**Controls of the flowgraph**

| **Control**          | **Options / range**           | **Meaning**                                                    |
|:---------------------|:------------------------------|:---------------------------------------------------------------|
| Centre frequency     | 50 – 1700 MHz (400 MHz)       | Choose a frequency with no transmission.                       |
| RX gain              | 0 – 49.6 dB (0 dB)            | Receiver gain.                                                 |
| Receiver samples     | Included, Off                 | Off leaves only the simulated noise and the tone.              |
| Test tone amplitude  | 0 – 0.5 (0)                   | Amplitude of the complex test tone added in software.          |
| Test tone frequency  | −900 to +900 kHz (50 kHz)     | Offset of the tone from the centre frequency.                  |
| Simulated ideal AWGN | σ = 0 – 0.3 per component (0) | Ideal Gaussian noise added in software.                        |
| Component analysed   | I, Q                          | Which part the PDF, autocorrelation, mean, σ and kurtosis use. |

## Procedure

1.  On the Deep Radio<sup>®</sup> Receiver, remove the antenna or choose a centre frequency with no transmission (400 MHz by default). Open `AWGN_RX.grc` and run it with an RX gain of 0 dB.

2.  **Time signal.** The I and Q samples should look random, with no visible pattern or periodicity.

3.  **Gaussian.** Compare the measured PDF with the Gaussian curve, and note the mean, σ, the excess kurtosis and the clipped percentage. Switch the component to Q and compare.

4.  **White.** Look at the average power spectrum: is it flat across the whole window? Note the DC spike at the centre, the roll-off towards the edges and any narrow spurious lines. Then look at the autocorrelation: is it zero for every lag except 0?

5.  **I and Q.** Read ρ~IQ~. Are I and Q uncorrelated?

6.  **Gain.** Raise the RX gain in steps (0, 10, 20, 30, 40 and 49.6 dB) and fill in Table 10.2. At which gain does clipping begin, and what happens to the PDF and the kurtosis?

7.  **The ideal model.** Set Receiver samples to *Off* and the simulated noise σ to the value measured at 20 dB gain. Compare all the displays with those of the receiver noise. Which departures of the receiver from the model can you now see?

8.  **Additive and independent.** Return to the receiver samples at 20 dB gain and add a test tone with an amplitude of about 2σ. Watch the time signal, the PDF, the kurtosis, the autocorrelation and the spectrum. Then raise the tone amplitude: does the noise floor in the spectrum change?

9.  **A real signal.** Connect the antenna and tune to an occupied band, for example an FM station ([Experiment 13](exp13-fm-transmission-and-reception.md)). Which of the four AWGN properties no longer hold for the received signal?

**Table 10.1: Receiver noise statistics versus gain (antenna removed, I component)**

| **RX gain (dB)** | **σ** | **Power (dBFS)** | **10 log~10~(2σ^2^)** | **Excess kurtosis** | **Clipped (%)** |
|:-----------------|:------|:-----------------|:----------------------|:--------------------|:----------------|
| 0                |       |                  |                       |                     |                 |
| 10               |       |                  |                       |                     |                 |
| 20               |       |                  |                       |                     |                 |
| 30               |       |                  |                       |                     |                 |
| 40               |       |                  |                       |                     |                 |
| 49.6             |       |                  |                       |                     |                 |

## Conclusion

The noise of the Deep Radio<sup>®</sup> Receiver with no signal present follows the AWGN model closely: its amplitude is Gaussian, I and Q are uncorrelated, its power spectrum is nearly flat and its autocorrelation is zero at every non-zero delay, and a signal simply adds to it. The departures from the ideal model (the filter roll-off at the band edges, the DC offset, spurious tones, the coarse 8-bit levels and clipping at high gain) come from the receiver hardware, and comparing the receiver with simulated ideal noise in the same flowgraph shows where the AWGN model of a real receiver stops being exact.
