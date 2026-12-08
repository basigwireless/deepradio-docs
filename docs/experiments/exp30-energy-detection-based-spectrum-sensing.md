# Experiment 30: Energy Detection-Based Spectrum Sensing

## Aim

To decide whether a frequency band is occupied by measuring the energy of the received signal with the receiver SDR and comparing it with a threshold.

## What you will learn

-   The binary hypothesis test behind spectrum sensing

-   How to compute a short-time spectrum with windowing and the FFT

-   How to compute the energy test statistic and choose a threshold for a target false-alarm probability

-   How the number of samples and the SNR affect the probability of detection

## Procedure

1.  Choose the band to sense. This experiment uses the GSM channel at 938.8 MHz, which is busy, so the detector should report 1.

2.  Capture the samples and compute the short-time spectrum. Each block of `m` = 256 samples overlaps the previous one by half, is multiplied by a Hamming window and transformed with the FFT:

    ```python
    import numpy as np
    import matplotlib.pyplot as plt

    fc, fs = 938.8e6, 2.4e6
    data = read_samples(fc, fs, 36, 3 * 256 * 1024)   # about 0.33 s; read_samples() from the Introduction

    x = data[2000:]                                # drop the start-up transient
    m, hop = 256, 128                              # FFT size, 50% overlap
    nb = (len(x) - m) // hop + 1
    blocks = np.stack([x[i*hop : i*hop + m] for i in range(nb)], axis=1)
    xmw = blocks * np.hamming(m)[:, None]          # window each block
    xmf = np.fft.fftshift(np.fft.fft(xmw, axis=0), axes=0)

    t_range = np.arange(nb) * hop / fs
    f_range = fc + np.fft.fftshift(np.fft.fftfreq(m, 1/fs))
    ```

    The original Wi-Guy script builds the same overlapping blocks with a sequence of `reshape` and `concatenate` calls; the list comprehension above does it more readably.

3.  Compute the energy in each bin (the squarer) and plot it as a spectrogram:

    ```python
    spec = np.abs(xmf)**2
    plt.pcolormesh(t_range, f_range/1e6, 10*np.log10(spec + 1e-12))
    plt.xlabel('Time, s'); plt.ylabel('Frequency, MHz'); plt.show()
    ```

4.  Average the energy across the band for each block (the test statistic) and plot it against time:

    ```python
    avg_energy = spec.mean(axis=0)               # one value per block
    plt.plot(t_range, avg_energy)
    plt.xlabel('Time, s'); plt.ylabel('Average energy'); plt.grid(); plt.show()
    ```

5.  Measure the noise level and set the threshold. Tune to a frequency with no signal (or disconnect the antenna), run steps 2 to 4 with the same gain, and set the threshold from the noise statistics:

    ```python
    from scipy.stats import norm
    noise_mean = avg_energy_idle.mean()            # from the idle capture
    noise_std = avg_energy_idle.std()
    Pfa = 0.01
    threshold = noise_mean + norm.isf(Pfa) * noise_std
    ```

6.  Compare the test statistic with the threshold for every block:

    ```python
    detect = (avg_energy > threshold).astype(int)
    plt.plot(t_range, detect)
    plt.xlabel('Time, s'); plt.ylabel('Decision Z'); plt.grid(); plt.show()
    print('Fraction of blocks busy:', detect.mean())
    ```

    The original script used a fixed threshold of 1. Because the energy depends on the gain and the FFT size, a fixed value has no meaning on its own; with the values in Figure 30.3 in the book (about 100) every block would be declared busy, even on an idle channel. Always derive the threshold from a noise measurement.

## Conclusion

The energy detector decides whether a band is occupied using only the received power and an estimate of the noise power. Its performance depends on the number of samples, the SNR and how accurately the noise power is known. Choosing the threshold from a measured noise level and a target false-alarm probability makes the decision meaningful and repeatable.
