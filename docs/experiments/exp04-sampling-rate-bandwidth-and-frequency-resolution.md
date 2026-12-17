# Experiment 4: Sampling Rate, Bandwidth and Frequency Resolution

!!! info "From the book"
    Part III, Signal Fundamentals. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To understand the relationship between the sampling rate, the observable bandwidth and the frequency resolution of a spectrum measured with the Deep Radio<sup>®</sup> Receiver.

## What you will learn

-   How the complex sampling rate sets the span of frequencies an SDR can observe at once

-   How the FFT size sets the frequency-bin spacing, and why a finer grid is not the same as better resolution

-   How the sampling rate sets the data rate that the SDR, the USB link and the computer must handle

-   Why the usable bandwidth of a real receiver is smaller than the nominal span

**Hardware:** the Deep Radio<sup>®</sup> Receiver with an antenna suited to the band being observed (the example uses the FM broadcast band). **Software:** Python 3 with NumPy and Matplotlib, and the `read_samples()` function from the Introduction.

## Procedure

### Part A: Capture and plot a spectrum

1.  Connect the antenna to the Deep Radio<sup>®</sup> Receiver. Choose a centre frequency with a known local signal. The program uses 100 MHz, in the FM broadcast band (88–108 MHz in India); change `fc` to a station that can be received at your location.

2.  Save the program below as `spectrum.py` in the same folder as the `read_samples()` function from the Introduction, and run it with `python3 spectrum.py`.

3.  The program plots the spectrum and prints the centre frequency, the sampling rate, the nominal bandwidth, the FFT bin spacing and the observation time. Check the printed values against Equations (4.1) and (4.2).

```python
import numpy as np
import matplotlib.pyplot as plt
# read_samples() is defined in the Introduction (Reading the samples in Python)

fc = 100e6                  # centre frequency: 100 MHz
fs = 2.4e6                  # sampling rate: 2.4 MS/s
N = 256 * 1024              # number of IQ samples
gain = 20                   # receive gain in dB

samples = read_samples(fc, fs, gain, N)

# Apply a Hann window
window = np.hanning(N)
windowed = samples * window

# FFT, with zero frequency moved to the centre
spectrum = np.fft.fftshift(np.fft.fft(windowed))

# Frequency axis relative to the centre frequency
freq = np.fft.fftshift(np.fft.fftfreq(N, d=1 / fs))

# Normalise for plotting
spectrum_db = 20 * np.log10(np.abs(spectrum) / np.sum(window) + 1e-12)

plt.figure(figsize=(10, 5))
plt.plot((freq + fc) / 1e6, spectrum_db)
plt.xlabel('Frequency (MHz)')
plt.ylabel('Magnitude (dBFS, approximate)')
plt.title('Deep Radio<sup>®</sup> Receiver spectrum')
plt.grid(True)
plt.tight_layout()
plt.show()

print(f"Centre frequency:     {fc/1e6:.2f} MHz")
print(f"Sampling rate:        {fs/1e6:.2f} MS/s")
print(f"Nominal bandwidth:    {fs/1e6:.2f} MHz")
print(f"FFT bin spacing:      {fs/N:.2f} Hz")
print(f"Observation duration: {N/fs*1e3:.2f} ms")
```

### Part B: Effect of the sampling rate

Keep the centre frequency fixed and change the sampling rate, as in Table 3.1.

**Table 4.1: Sampling rate and nominal observable bandwidth**

| **Sampling rate** | **Nominal bandwidth** | **Frequency span** |
|:------------------|:----------------------|:-------------------|
| 1.0 MS/s          | 1.0 MHz               | *f*~c~ ± 0.5 MHz   |
| 1.6 MS/s          | 1.6 MHz               | *f*~c~ ± 0.8 MHz   |
| 2.0 MS/s          | 2.0 MHz               | *f*~c~ ± 1.0 MHz   |
| 2.4 MS/s          | 2.4 MHz               | *f*~c~ ± 1.2 MHz   |

1.  Set `fs` to each sampling rate in Table 4.1 in turn, keeping `fc` the same.

2.  Capture the samples and plot the spectrum for each rate.

3.  Compare the frequency span shown in each plot with the table.

4.  Note which signals appear or disappear at the edges of the span as the sampling rate changes.

### Part C: Effect of the FFT size

Keep the sampling rate at 2.4 MS/s and change the FFT size, as in Table 3.2. The program below takes one capture and calculates the spectrum with each FFT size, using the first *N* samples.

**Table 4.2: FFT size and frequency-bin spacing at 2.4 MS/s**

| **FFT size (*N*)** | **Bin spacing** | **Observation time** |
|:-------------------|:----------------|:---------------------|
| 1024               | 2343.75 Hz      | 0.43 ms              |
| 2048               | 1171.88 Hz      | 0.85 ms              |
| 4096               | 585.94 Hz       | 1.71 ms              |
| 8192               | 292.97 Hz       | 3.41 ms              |

```python
fs = 2.4e6
samples = read_samples(fc, fs, gain, 64 * 1024)
samples = samples[2000:]                        # discard the start-up transient

plt.figure(figsize=(10, 5))
for N in [1024, 2048, 4096, 8192]:
    w = np.hanning(N)
    X = np.fft.fftshift(np.fft.fft(samples[:N] * w))
    f = np.fft.fftshift(np.fft.fftfreq(N, d=1 / fs))
    X_db = 20 * np.log10(np.abs(X) / np.sum(w) + 1e-12)
    plt.plot((f + fc) / 1e6, X_db, label=f'N = {N}, bin spacing = {fs/N:.0f} Hz')
plt.xlabel('Frequency (MHz)')
plt.ylabel('Magnitude (dBFS, approximate)')
plt.legend()
plt.grid(True)
plt.show()
```

1.  Run the program and compare the four spectra.

2.  Zoom in on one signal (with the magnifier of the plot window) and compare the bin spacing of the four curves.

3.  Note whether nearby spectral components become easier to tell apart as *N* increases.

### Part D: Data rate

1.  Calculate the raw data rate with Equation (4.4) for each sampling rate of Table 3.1.

2.  Time the capture of 10 seconds of samples at 2.4 MS/s and check the memory used by the array with `samples.nbytes`. Compare it with the packed 8-bit size.

## Conclusion

A complex receiver sampling at *f*~s~ observes a nominal bandwidth of *f*~s~ centred on the tuned frequency, of which the edges are reduced by the receiver’s filter. An FFT of *N* samples divides this span into bins *f*~s~/*N* apart, which requires an observation time of *N*/*f*~s~. Higher sampling rates widen the view but increase the data rate in proportion, which sets the practical limit for the receiver, the USB link and the computer.
