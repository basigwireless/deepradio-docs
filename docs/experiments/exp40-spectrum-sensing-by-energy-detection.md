# Experiment 40: Spectrum Sensing by Energy Detection

!!! info "From the book"
    Part XIII, Cognitive Radio. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To decide whether a frequency band is occupied by measuring the energy of the received signal and comparing it with a threshold, using a primary-user transmitter flowgraph (ED_TX) that sends random data in GSM-like bursts and an energy-detector receiver flowgraph (ED_RX) in YESDR Studio, both tunable over a range of carrier frequencies, and to measure the probabilities of false alarm and detection over the air.

## What you will learn

-   The binary hypothesis test behind spectrum sensing

-   How a short-time spectrum is computed with windowing and the FFT, and how the energy in a chosen band is turned into a test statistic

-   How to set the threshold from the noise power and a target false-alarm probability

-   How the sensing bandwidth, the FFT size and the number of averaged blocks set the sensing time and the weakest signal that can be detected

-   How the burst structure of a TDMA signal such as GSM affects its detection

-   How to measure *P*~fa~ and *P*~d~ with real radios, and why an error in the noise power limits detection (the SNR wall)

## The flowgraphs

Two flowgraphs are used. They are in the `flowgraphs` folder of the course files as `ED_TX.grc` (Deep Radio<sup>®</sup> Transmitter) and `ED_RX.grc` (Deep Radio<sup>®</sup> Receiver). Both carry the YESDR Studio banner, and both have a **Carrier frequency** control (50–1700 MHz, 866 MHz by default) so that the two radios can be moved together to another frequency.

### Transmitter: ED_TX

The transmitter plays the part of the primary user. It runs at 13/6 = 2.1667 MS/s, exactly 8 samples per GSM bit. The **Primary User Generator** is an Embedded Python block that makes one of three signals:

-   **GSM-like bursts** (the default): random data in normal bursts, GMSK-modulated, in the first 1 to 8 time slots of each TDMA frame (the **Active time slots** control).

-   **Band-limited noise**: complex Gaussian noise filtered by a 255-tap low-pass FIR filter to the chosen bandwidth, which looks like an OFDM, LTE or 5G signal on a spectrum analyser.

-   **Single tone**: an unmodulated carrier.

Each burst is built from new random bits:

```python
r = rng.integers(0, 2, 114)                               # random data
bits = np.concatenate([[0,0,0], r[:57], [0], TSC0, [0], r[57:], [0,0,0]])
d = np.concatenate([[bits[0]], bits[1:] ^ bits[:-1]])     # differential encoding
x = np.zeros(len(d) * S); x[::S] = 1.0 - 2.0 * d          # S = 8 samples per bit
f = np.convolve(x, g)                 # g: Gaussian (BT = 0.3) frequency pulse
s = np.exp(1j * np.pi / 2 * np.cumsum(f))                 # +-90 degrees per bit
```

The burst is ramped up and down over two bits and placed in its 577 µs slot; the remaining slots of the frame are silent. On top of the slot structure, the signal is switched ON and OFF according to the chosen activity:

```python
if mode == 0:                                  # always ON
    return np.ones(L)
if mode == 1:                                  # always OFF
    return np.zeros(L)
if mode == 2:                                  # periodic: ON for duty*P samples
    k = (self._n + np.arange(L)) % P
    self._n = int((self._n + L) % P)
    return (k < duty * P).astype(float)
# mode 3: random ON/OFF, exponential ON and OFF times with means
# duty*P and (1-duty)*P (a two-state Markov source, as in Experiment 41)
```

The signal is scaled by the **Signal level** control (0 dB is full scale), shifted 250 kHz above the carrier, away from the receiver’s DC spike, and sent to the **Deep Radio<sup>®</sup> Sink** at the chosen carrier frequency. Two **Keep 1 in N** blocks (N = 200) reduce the transmit state (1 during a burst, 0 when silent) and the signal magnitude to 10.8 kS/s for a **QT GUI Time Sink**, which shows 0.5 s of activity, and a **QT GUI Frequency Sink** shows the transmitted spectrum.

### Receiver: ED_RX

The receiver follows Figure 40.1 step by step.

**Step 1 – Capture (Deep Radio<sup>®</sup> Source).** The Deep Radio<sup>®</sup> Receiver delivers IQ samples at 1.92 MS/s, centred on the chosen carrier frequency. The sensed band is centred 250 kHz above it, so to sense a carrier at *f*~c~ the Carrier frequency control is set to *f*~c~ − 0.25 MHz.

**Step 2 – Select the band (Frequency Xlating FIR Filter).** The filter shifts the band at 250 kHz plus the Frequency offset correction down to 0 Hz, keeps ±120 kHz with a low-pass filter, and decimates by 4 to 480 kS/s. The widest sensing band, 200 kHz (the default, matched to a GSM carrier), fits inside it.

**Step 3 – Test noise (Noise Source, Add).** Optional complex Gaussian noise of the chosen amplitude is added, to lower the SNR or to change the noise power after it has been measured.

**Step 4 – Energy Detector.** This Embedded Python block windows each block of *N* samples, takes the FFT, keeps the *K* bins within ±*B*/2 of 0 Hz and averages \|*X*(*k*)\|^2^ over them and over *M* blocks, which is Equation (40.3):

```python
blocks = buf.reshape(G * M, N) * win            # window each block of N samples
X = np.fft.fft(blocks, axis=1)                  # N-point FFT, Eq. (40.2)
e = np.mean(np.abs(X[:, bins])**2, axis=1) / np.sum(win**2)   # K bins inside B
T = e.reshape(G, M).mean(axis=1)                # average over M blocks, Eq. (40.3)
```

While the **Noise estimate** control is set to *Learn*, the block averages the last 2 s of *T* values to estimate σ~w~^2^; set to *Hold*, it keeps that estimate. Learn only while the transmitter is OFF. If the noise is learnt while the primary user is active, the bursts are averaged into the ‘noise’, the noise power reads far above the level of *T* on an idle channel, and the threshold sits close to the signal level, so weaker or shorter bursts are missed and the estimated SNR is far too low. The threshold is then set in one of three ways:

-   **Theory**: from σ~w~^2^, *P*~fa~ and *K*~eff~*M*, using the gamma form of Equation (40.6).

-   **Measured**: from the mean and spread of the *T* values recorded while learning the noise, with no theory needed.

-   **Fixed margin**: a fixed number of decibels above σ~w~^2^, as many practical systems do. *P*~fa~ is then not controlled.

```python
a = Keff * M                                    # independent samples
lam = sigma2 * gamma.isf(Pfa, a=a, scale=1/a)   # exact form of Eq. (40.6)
z = 1.0 if T > lam else 0.0                     # Eq. (40.4)
```

The block has six outputs, each holding its value until the next decision: *T* and λ in dB, the decision *Z*, the noise power, the estimated SNR in the band (the mean of *T* over the last 0.2 s divided by σ~w~^2^, minus 1) and the percentage of decisions that were *busy* over the last second. With the transmitter OFF this percentage is the measured *P*~fa~; with it ON, the measured *P*~d~.

**Step 5 – Displays.** Six **Keep 1 in N** blocks (N = 48) reduce the outputs to 10 kS/s. One **QT GUI Time Sink** shows *T* and λ in dB over 0.5 s on a fixed scale of −80 to 0 dB, a second, of the same width and directly below it, shows the decision *Z* on the same time axis, and a **QT GUI Number Sink** shows the noise power, the estimated SNR and the busy percentage. A **QT GUI Frequency Sink** shows the spectrum at 480 kS/s, with the primary user at 0 Hz.

**Controls of the two flowgraphs**

| **Control**                      | **Options / range**                                                 | **Meaning**                                                   |
|:---------------------------------|:--------------------------------------------------------------------|:--------------------------------------------------------------|
| Carrier frequency (TX and RX)    | 50 – 1700 MHz (866 MHz)                                             | Carrier of both radios; set both to the same value.           |
| Primary user activity (TX)       | Always ON, Always OFF, Periodic ON/OFF, Random ON/OFF               | When the primary user transmits.                              |
| Signal type (TX)                 | GSM-like bursts (GMSK), band-limited noise (OFDM-like), single tone | What the primary user transmits.                              |
| Active time slots (TX)           | 1 – 8 (8)                                                           | GSM slots per TDMA frame that carry a burst; 8 is continuous. |
| Noise signal bandwidth (TX)      | 25, 50, 100, 200 kHz (100 kHz)                                      | Bandwidth of the band-limited noise signal.                   |
| ON+OFF period (TX)               | 5 – 200 ms (50 ms)                                                  | Period of the periodic mode; mean period of the random mode.  |
| Duty cycle (TX)                  | 0.05 – 0.95 (0.5)                                                   | Fraction of the time the primary user is ON.                  |
| Signal level (TX)                | −40 to 0 dB (−10 dB)                                                | Digital level of the signal; the fine control of the SNR.     |
| TX VGA gain / RX gain            | 0 – 47 dB / 0 – 49.6 dB                                             | Transmit and receive gain.                                    |
| Frequency offset correction (RX) | −50 to +50 kHz (0)                                                  | Tuning correction between the two radios.                     |
| Sensing bandwidth B (RX)         | 25, 50, 100, 200 kHz (200 kHz)                                      | Width of the band whose energy is measured.                   |
| FFT size N (RX)                  | 64 – 2048 (256)                                                     | Block length; sets the bin width *f*~s~/*N*.                  |
| Blocks averaged M (RX)           | 1 – 64 (4)                                                          | Blocks per decision; the sensing time is *NM*/*f*~s~.         |
| Target Pfa (RX)                  | 0.1, 0.05, 0.01, 0.001 (0.01)                                       | False-alarm probability used to set the threshold.            |
| Threshold (RX)                   | Theory, Measured, Fixed margin                                      | How the threshold is set.                                     |
| Noise estimate (RX)              | Learn, Hold                                                         | Learn only while the transmitter is OFF.                      |
| Fixed margin (RX)                | 0 – 10 dB (3 dB)                                                    | Threshold above the noise power in Fixed margin mode.         |
| Added noise amplitude (RX)       | 0 – 0.05                                                            | Extra Gaussian noise added after the filter.                  |

**Transmitting legally.** As in [Experiment 8](exp08-occupied-bandwidth-of-a-transmitted-signal.md), the 865–867 MHz band is licence-exempt in India for low-power short-range devices. The transmitted signal lies 125–375 kHz above the carrier, so over the air keep the transmitter’s Carrier frequency between 865.0 and 866.6 MHz. The control goes up to 1700 MHz for cabled tests only: never transmit a GSM-like signal over the air in a GSM or other licensed band. Keep the transmit gain low, or connect the two radios by a cable with a 30–40 dB attenuator. The receiver may be tuned anywhere in its range.

## Procedure

### Part A: Sensing a primary user with the flowgraphs

1.  Open `ED_TX.grc` on the Deep Radio<sup>®</sup> Transmitter and `ED_RX.grc` on the Deep Radio<sup>®</sup> Receiver. Leave every control at its default value: GSM-like bursts with all eight slots active, a carrier of 866 MHz on both, and a 200 kHz sensing band.

2.  **Align the frequencies.** Run both flowgraphs with the activity set to *Always ON*. On the receiver’s Frequency Sink the GSM-like signal, about 200 kHz wide, should sit centred on 0 Hz. If it is shifted, move the **Frequency offset correction** slider until it is centred (typically within ±20 kHz).

3.  **Measure the noise.** Set the activity to *Always OFF*. On the receiver, set the **Noise estimate** to *Learn* and wait at least 3 s, then set it to *Hold*. Note the noise power shown in the Number Sink.

4.  **Measure the false-alarm probability.** With the transmitter still OFF, read the busy percentage for *P*~fa~ = 0.1, 0.05 and 0.01, with the threshold set to *Theory* and then to *Measured*. Each reading varies from second to second; take the average of about ten readings. Record the values in Table 39.1.

5.  **Measure the probability of detection.** Set the activity to *Always ON* and *P*~fa~ to 0.01. Starting from a level at which the busy percentage is 100 %, lower the **Signal level** in steps of 2 dB. At each step, record the estimated SNR and the busy percentage (*P*~d~) in Table 40.2, and compute the theoretical *P*~d~ from Equation (40.7) with *K*~eff~*M* = 236. Repeat with the signal type set to band-limited noise of 200 kHz bandwidth.

6.  **Sensing time.** At a signal level where *P*~d~ is about 0.5, change **Blocks averaged M** from 1 to 4, 16 and 64. After each change, set the transmitter OFF, learn the noise again, set it ON, and record *P*~d~. Compare with the SNRs given below Figure 39.2.

7.  **Activity.** Set the activity to *Periodic ON/OFF* with a 50 ms period and a duty cycle of 0.3. Compare the decision *Z* with the ON/OFF state on the transmitter’s Time Sink. Then select *Random ON/OFF*; this is the kind of activity that [Experiment 41](exp41-primary-user-activity-prediction-with-svm-cnn-and-lstm.md) learns to predict.

8.  **TDMA slots.** Return to *Always ON* at a signal level where *P*~d~ is close to 1 with eight slots. Set the **Active time slots** to 4, 2 and 1, and record the busy percentage for *M* = 1, 4, 16 and 64. Watch the transmitter’s Time Sink to see the bursts in the 4.615 ms frame.

9.  **Changing the carrier.** Move the Carrier frequency of both flowgraphs to 865.5 MHz. Learn the noise again (transmitter OFF), then check that the detector works as before. The noise estimate must be renewed after every change of frequency or gain.

10. **Noise uncertainty.** With the transmitter OFF, learn and hold the noise, using the *Theory* threshold and *M* = 16. Raise the **Added noise amplitude** slowly from 0. Note the added amplitude at which the busy percentage rises well above *P*~fa~, and the change in noise power (learn the noise briefly to read it, then return to *Hold* and to the previous amplitude). Repeat with *M* = 64. Is the detector more or less sensitive to the noise error when *M* is larger?

11. **Sensing a real GSM carrier (receiver only).** Stop the transmitter. With the receiver alone, set the Carrier frequency to a frequency in the GSM-900 downlink band (935–960 MHz) that is idle, learn the noise and hold it. Then set it to a busy GSM carrier minus 0.25 MHz (for example 938.55 MHz for the carrier at 938.8 MHz used in Part B) and read the busy percentage. Compare its Time Sinks with those of the GSM-like transmitter.

**Table 40.1: Measured false-alarm probability (transmitter OFF)**

| **Target Pfa** | **Threshold (dB)** | **Pfa, Theory** | **Pfa, Measured** |
|:---------------|:-------------------|:----------------|:------------------|
| 0.1            |                    |                 |                   |
| 0.05           |                    |                 |                   |
| 0.01           |                    |                 |                   |

**Table 40.2: Probability of detection versus SNR (GSM-like bursts, 8 slots; B = 200 kHz, N = 256, M = 4, Pfa = 0.01)**

| **Signal level (dB)** | **Estimated SNR (dB)** | **Pd measured** | **Pd, Eq. (40.7)** |
|:----------------------|:-----------------------|:----------------|:-------------------|
|                       |                        |                 |                    |
|                       |                        |                 |                    |
|                       |                        |                 |                    |
|                       |                        |                 |                    |
|                       |                        |                 |                    |
|                       |                        |                 |                    |

### Part B: Offline analysis of a recorded band

The same detector can be applied to a recording in Python. This part senses the GSM downlink channel at 938.8 MHz with the receiver SDR alone.

1.  Capture the samples and compute the short-time spectrum. Each block of `m` = 256 samples overlaps the previous one by half, is multiplied by a Hamming window and transformed with the FFT:

    ```python
    import numpy as np
    import matplotlib.pyplot as plt

    fc, fs = 938.8e6, 2.4e6
    data = read_samples(fc, fs, 36, 3 * 256 * 1024)   # about 0.33 s; read_samples() from the Introduction

    def short_time_spectrum(data, m=256, hop=128):
        x = data[2000:]                                # drop the start-up transient
        nb = (len(x) - m) // hop + 1
        blocks = np.stack([x[i*hop : i*hop + m] for i in range(nb)], axis=1)
        xmw = blocks * np.hamming(m)[:, None]          # window each block
        xmf = np.fft.fftshift(np.fft.fft(xmw, axis=0), axes=0)
        t = np.arange(nb) * hop / fs
        return t, np.abs(xmf)**2                       # squarer: energy in each bin

    t_range, spec = short_time_spectrum(data)
    f_range = fc + np.fft.fftshift(np.fft.fftfreq(256, 1/fs))
    ```

    The original Wi-Guy script builds the same overlapping blocks with a sequence of `reshape` and `concatenate` calls; the list comprehension above does it more readably.

2.  Plot the energy in each bin as a spectrogram:

    ```python
    plt.pcolormesh(t_range, f_range/1e6, 10*np.log10(spec + 1e-12))
    plt.xlabel('Time, s'); plt.ylabel('Frequency, MHz'); plt.show()
    ```

3.  Average the energy across the band for each block (the test statistic) and plot it against time:

    ```python
    avg_energy = spec.mean(axis=0)               # one value per block
    plt.plot(t_range, avg_energy)
    plt.xlabel('Time, s'); plt.ylabel('Average energy'); plt.grid(); plt.show()
    ```

4.  Measure the noise level and set the threshold. Record a frequency with no signal, or disconnect the antenna, with the same gain, and set the threshold from its statistics:

    ```python
    from scipy.stats import norm
    fc_idle = 1.2e9          # example only: use a frequency found idle in Experiment 5
    idle = read_samples(fc_idle, fs, 36, 3 * 256 * 1024)
    _, spec_idle = short_time_spectrum(idle)
    avg_energy_idle = spec_idle.mean(axis=0)
    Pfa = 0.01
    threshold = avg_energy_idle.mean() + norm.isf(Pfa) * avg_energy_idle.std()
    ```

5.  Compare the test statistic with the threshold for every block:

    ```python
    detect = (avg_energy > threshold).astype(int)
    plt.plot(t_range, detect)
    plt.xlabel('Time, s'); plt.ylabel('Decision Z'); plt.grid(); plt.show()
    print('Fraction of blocks busy:', detect.mean())
    ```

    The original script used a fixed threshold of 1. Because the energy depends on the gain and the FFT size, a fixed value has no meaning on its own; with the values in Figure 40.3 (about 100) every block would be declared busy, even on an idle channel. Always derive the threshold from a noise measurement.

## Conclusion

The energy detector decides whether a band is occupied using only the received power in the band and an estimate of the noise power. Its performance depends on the product of the sensing bandwidth and the sensing time, on the SNR in the band, and on how accurately the noise power is known. Choosing the threshold from a measured noise level and a target false-alarm probability makes the decision meaningful and repeatable, and the ED_TX and ED_RX flowgraphs let both error probabilities be measured with real radios.
