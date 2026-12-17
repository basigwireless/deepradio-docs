# Experiment 11: Small-Scale Fading: Rayleigh and Rician Channels

!!! info "From the book"
    Part IV, Channel Modeling. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To transmit a test tone, either over a real radio path or through a software fading channel of known type, Doppler shift and K-factor, and to receive it with the FADING_TX and FADING_RX flowgraphs in YESDR Studio. The receiver measures the distribution of the received envelope, the Rician K-factor and the Nakagami parameter *m*, classifies the channel as Rayleigh or Rician, and estimates the maximum Doppler shift and the coherence time from the autocorrelation.

**Hardware:** Deep Radio<sup>®</sup> Transmitter and Deep Radio<sup>®</sup> Receiver. **Software:** YESDR Studio.

## What you will learn

-   How multipath propagation and motion cause small-scale fading and Doppler shift

-   Why the envelope of a multipath signal follows the Rayleigh distribution with no line of sight, and the Rician distribution with one

-   What the Rician K-factor and the Nakagami-*m* parameter describe, and how to estimate them from the envelope

-   How the autocorrelation of the channel, the maximum Doppler shift and the coherence time are related

-   How to create line-of-sight, non-line-of-sight and moving conditions and watch the measurements change

## The flowgraphs

Two flowgraphs are used. They are in the `flowgraphs` folder of the course files as `FADING_TX.grc` (Deep Radio<sup>®</sup> Transmitter) and `FADING_RX.grc` (Deep Radio<sup>®</sup> Receiver). Both carry the YESDR Studio banner and a Carrier frequency control (866 MHz by default). As in Experiments [13](exp13-fm-transmission-and-reception.md) and [14](exp14-am-transmission-and-reception.md), both radios are tuned 250 kHz below the carrier and the signal is shifted by 250 kHz in software, so the carrier frequency control gives the frequency of the tone itself.

### Transmitter: FADING_TX

**Step 1 – Fading Channel Emulator.** This Embedded Python block makes the complex channel gain *g*(*t*) at 4 kS/s: *g* = 1 for *None* (a steady tone), Equation (11.7) for *Rayleigh* and Equation (11.10) for *Rician*, with the chosen maximum Doppler shift *f*~m~ (0.5–200 Hz) and K-factor. The phases of the paths advance continuously, so *f*~m~ and *K* can be changed while the flowgraph runs. The core of the block is:

```python
w = 2 * np.pi * fm / fs * cos_theta                  # rad/sample, each path
ph = phase[:, None] + w[:, None] * n[None, :]        # N paths x L samples
g = np.exp(1j * ph).sum(axis=0) / np.sqrt(N)         # Rayleigh, Eq. (11.7)
if model == 2:
    K = 10 ** (k_db / 10)
    g = np.sqrt(K / (K + 1)) + np.sqrt(1 / (K + 1)) * g   # Rician, Eq. (11.10)
```

**Step 2 – To the radio (Rational Resampler, Signal Source, Multiply, Deep Radio<sup>®</sup> Sink).** The gain is interpolated by 500 to 2 MS/s and multiplied by a 250 kHz complex tone of amplitude 0.3 (which leaves room for fading peaks up to 3.3 times the RMS level), so the transmitter sends the tone multiplied by *g*(*t*).

**Step 3 – Displays.** A Time Sink shows the envelope 20 log~10~\|*g*\| over 4 s, and a Frequency Sink shows the Doppler spectrum of *g*(*t*): for Rayleigh fading a U-shaped spectrum confined to ±*f*~m~, for Rician fading the same with a line at 0 Hz from the line-of-sight path.

### Receiver: FADING_RX

**Step 1 – Capture and channel selection (Deep Radio<sup>®</sup> Source, Frequency Xlating FIR Filter, Low Pass Filter).** The Deep Radio<sup>®</sup> Receiver delivers 1.92 MS/s. The Frequency Xlating FIR Filter shifts the tone (plus the Frequency offset correction) to 0 Hz, keeps ±10 kHz and decimates by 40 to 48 kS/s; the Low Pass Filter keeps ±1.5 kHz and decimates by 12 to 4 kS/s. The narrow channel removes most of the receiver noise (a 3 kHz band out of 1.92 MHz, about 28 dB less noise), which matters because noise also has a Rayleigh envelope and would make any weak signal look like Rayleigh fading. The Doppler spread of at most ±200 Hz fits easily inside it.

**Step 2 – Coarse offset (AM Meter).** The same block as in AM_RX ([Experiment 14](exp14-am-transmission-and-reception.md)) measures the frequency offset of the tone at 48 kS/s, over ±10 kHz. The two radios’ oscillators may differ by several kilohertz; add the reading to the Frequency offset correction until the tone is inside the ±1.5 kHz channel.

**Step 3 – Fading Analyzer.** This Embedded Python block analyses the last 10 s (2–20 s) of the tone every 0.5 s:

-   it measures the remaining frequency offset (the fine offset) and turns the tone back to 0 Hz by it;

-   it normalises the envelope by its RMS value √Ω and draws its histogram, together with the Rayleigh PDF and the Rician PDF for the estimated *K*;

-   it estimates *m* and *K* from the moments of *r*^2^ (Equations 11.12 and 11.13) and gives the verdict;

-   it removes the line-of-sight tone, computes the autocorrelation of the scattered part and finds τ~0.5~, *f*~m~ and *T*~c~ (Equation 11.15), and draws *J*~0~(2π*f*~m~τ) for comparison.

```python
gam = np.var(r2) / om**2                 # Eq. (11.12)
m = 1 / gam
s = np.sqrt(max(1 - gam, 0))
K = s / (1 - s)                          # Eq. (11.13)
t05 = first lag where R(tau) < 0.5       # from the autocorrelation
fm = 1.5211 / (2 * np.pi * t05)          # Eq. (11.15)
Tc = 0.423 / fm
```

**Step 4 – Displays.** A Number Sink shows Ω in dBFS, *K* in dB, *m*, *f*~m~, *T*~c~, the verdict and the fine and coarse offsets. A Time Sink shows the received envelope in dB relative to its RMS level over 4 s; two Vector Sinks show the measured PDF with the Rayleigh and Rician curves, and the measured autocorrelation with the *J*~0~ curve; two Frequency Sinks show the captured band and the Doppler spectrum of the received tone. All have fixed scales.

**Controls of the two flowgraphs**

| **Control**                      | **Options / range**               | **Meaning**                                                        |
|:---------------------------------|:----------------------------------|:-------------------------------------------------------------------|
| Carrier frequency (TX and RX)    | 50 – 1700 MHz (866 MHz)           | Frequency of the test tone; set both the same.                     |
| Emulated channel (TX)            | None, Rayleigh, Rician (Rayleigh) | The software channel applied to the tone.                          |
| Maximum Doppler shift (TX)       | 0.5 – 200 Hz (10 Hz)              | *f*~m~ of the emulated channel.                                    |
| Rician K-factor (TX)             | −10 to +20 dB (6 dB)              | Used when the channel is Rician.                                   |
| TX VGA gain / RX gain            | 0 – 47 dB (10) / 0 – 49.6 dB (20) | Transmit and receive gain.                                         |
| Frequency offset correction (RX) | −50 to +50 kHz (0)                | Brings the tone inside the ±1.5 kHz channel.                       |
| Analysis window (RX)             | 2, 5, 10, 20 s (10 s)             | Longer windows hold more fades and give steadier estimates.        |
| Autocorrelation span (RX)        | 50 ms, 200 ms, 1 s (200 ms)       | Use 1 s for slow fading (*f*~m~ below about 5 Hz), 50 ms for fast. |
| Rician threshold (RX)            | −10 to +10 dB (0 dB)              | The channel is called Rician when *K* is above it.                 |

**Transmitting legally.** The 865–867 MHz band is licence-exempt in India for low-power short-range devices; the tone and its Doppler spread are narrow, so any carrier between 865.1 and 866.9 MHz keeps the signal inside the band. Keep the transmit gain low, or connect the two radios by a cable with a 30–40 dB attenuator.

## Procedure

### Part A: Emulated fading channels

For Part A the radio path should be steady: connect the two radios by a cable with an attenuator, or keep both antennas still with a clear line of sight between them.

1.  Open `FADING_TX.grc` on the Deep Radio<sup>®</sup> Transmitter and `FADING_RX.grc` on the Deep Radio<sup>®</sup> Receiver, with the same carrier frequency. Set the emulated channel to *None* and run both.

2.  **Frequency alignment.** Find the tone on the captured-band spectrum, 250 kHz right of centre. Add the coarse offset reading to the Frequency offset correction (it is in kHz, the reading in Hz), then refine it with the fine offset until that is within about ±20 Hz.

3.  **A steady tone.** With no emulated fading, the envelope should be nearly flat, the PDF a narrow peak near 1, *K* large (above 15 dB), *m* much greater than 1 and the verdict 1 (Rician). Note Ω; it should be at least 20 dB above the level you read with the transmitter stopped.

4.  **Rayleigh fading.** Select *Rayleigh* with *f*~m~ = 10 Hz. Watch the deep fades of the envelope on both flowgraphs, the U-shaped Doppler spectrum confined to ±10 Hz, and the measured PDF settling onto the Rayleigh curve. After 10 s, record *K*, *m* and the verdict.

5.  **Doppler and coherence time.** For each *f*~m~ in Table 11.1, wait one analysis window and record the measured *f*~m~ and *T*~c~. Use an autocorrelation span of 1 s for 2 and 5 Hz and of 50 ms for 100 and 200 Hz. Compare with Equation (11.15).

6.  **Rician fading.** Select *Rician* with *f*~m~ = 20 Hz. For each K-factor in Table 11.2, record the measured *K*, *m* and the verdict, and compare *m* with Equation (11.11).

7.  **The analysis window.** With Rayleigh fading at *f*~m~ = 5 Hz, watch *K* and *m* for 30 s with a window of 2 s and then of 20 s. Which window gives steadier readings, and why?

**Table 11.1: Doppler shift and coherence time (Rayleigh fading)**

| **f~m~ set (Hz)** | **f~m~ measured (Hz)** | **T~c~ measured (ms)** | **T~c~ = 0.423/f~m~ (ms)** | **Speed at 866 MHz (km/h)** |
|:------------------|:-----------------------|:-----------------------|:---------------------------|:----------------------------|
| 2                 |                        |                        | 211.5                      | 2.5                         |
| 5                 |                        |                        | 84.6                       | 6.2                         |
| 20                |                        |                        | 21.2                       | 24.9                        |
| 50                |                        |                        | 8.5                        | 62.4                        |
| 100               |                        |                        | 4.2                        | 124.7                       |
| 200               |                        |                        | 2.1                        | 249.4                       |

**Table 11.2: K-factor and Nakagami m (Rician fading, f~m~ = 20 Hz)**

| **K set (dB)** | **K measured (dB)** | **m measured** | **m, Eq. (11.11)** | **Verdict** |
|:---------------|:--------------------|:---------------|:-------------------|:------------|
| −10            |                     |                | 1.01               |             |
| 0              |                     |                | 1.33               |             |
| 3              |                     |                | 1.80               |             |
| 6              |                     |                | 2.77               |             |
| 10             |                     |                | 5.76               |             |
| 20             |                     |                | 50.8               |             |

### Part B: A real radio channel

1.  Set the emulated channel to *None* and use the antennas, a few metres apart, with a low transmit gain.

2.  **Line of sight.** Point the antennas at each other with nothing in between. Record *K*, *m* and the verdict.

3.  **No line of sight.** Block the direct path (stand between the antennas, or put the receiver in another room) so that mainly reflections arrive. How do *K* and the PDF change?

4.  **Motion.** Walk slowly with the receiving antenna, at a steady pace, with the autocorrelation span at 1 s. Read *f*~m~ and *T*~c~, and calculate your speed from Equation (11.2). Then keep the antenna still and wave a metal sheet near it.

## Conclusion

The envelope of a multipath channel follows the Rayleigh distribution when there is no dominant path and the Rician distribution when there is one, and the Rician K-factor and the Nakagami parameter *m* summarise how severe the fading is. The rate of fading is set by the Doppler shift: the autocorrelation of the channel follows *J*~0~(2π*f*~m~τ), and its width gives the coherence time. The channel emulator of FADING_TX made these properties controllable, and FADING_RX measured them live, on emulated and on real radio channels.
