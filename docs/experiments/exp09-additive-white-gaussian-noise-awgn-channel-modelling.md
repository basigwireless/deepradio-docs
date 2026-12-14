# Experiment 9: Additive White Gaussian Noise (AWGN) Channel Modelling

## Aim

To capture the noise of the Deep Radio<sup>®</sup> Receiver with no signal present, and to verify the properties of the additive white Gaussian noise (AWGN) channel model: a Gaussian amplitude distribution, a flat power spectrum and an autocorrelation that is zero for every non-zero time offset.

## What you will learn

-   What the AWGN channel model is, and why it is the starting point for the analysis of communication systems

-   The four properties of AWGN: additive, independent of the signal, white and Gaussian

-   How to compare the measured probability density function (PDF) of noise samples with the Gaussian PDF

-   How to estimate the power spectrum of noise by averaging, and the autocorrelation of noise samples

-   Why the noise of a real receiver is close to, but not exactly, white

**Hardware:** the Deep Radio<sup>®</sup> Receiver. The antenna can be removed, or the receiver tuned to a frequency with no transmission, so that only the receiver’s own noise is captured. **Software:** Python 3 with NumPy and Matplotlib, and the `read_samples()` function from the Introduction.

## Procedure

1.  On the Deep Radio<sup>®</sup> Receiver, remove the antenna or choose a centre frequency with no transmission. The program uses 400 MHz with a receive gain of 0 dB. Check with GQRX ([Experiment 4](exp04-spectrum-analysis-using-gqrx.md)) that the band is empty if you are unsure.

2.  Save the program below as `awgn.py` in the same folder as the `read_samples()` function from the Introduction, and run it with `python3 awgn.py`. It captures the noise samples and saves four plots.

3.  Look at the time signal (`awgn_time.png`). It should look random, with no visible pattern or periodicity.

4.  Compare the measured histogram with the Gaussian curve (`awgn_pdf.png`), and note the mean and standard deviation the program prints.

5.  Look at the average power spectrum (`awgn_spectrum.png`) and the autocorrelation (`awgn_autocorrelation.png`), and check them against Equation (9.3) in the book.

6.  Repeat with a receive gain of 20 dB and 40 dB, and with the antenna connected, and compare the results.

```python
import numpy as np
import matplotlib.pyplot as plt
## read_samples() is defined in the Introduction (Reading the samples in Python)

fc = 400e6                  # centre frequency in Hz: choose one with no transmission
fs = 2.4e6                  # sample rate in S/s
gain = 0                    # receive gain in dB

print('Capturing samples at frequency: %.1f MHz' % (fc / 1e6))
iq = read_samples(fc, fs, gain, 8 * 2560)
iq = iq[2000:]              # discard the first 2000 samples (start-up transient)
x = iq.real                 # the in-phase (I) part

## 1. Received noise in time
n = 2500
t = np.arange(1, n) / fs * 1e3            # time in ms
plt.figure()
plt.plot(t, x[1:n])
plt.xlabel('Time (ms)')
plt.ylabel('Received signal amplitude')
plt.grid()
plt.savefig('awgn_time.png', bbox_inches='tight', pad_inches=0.5)
plt.close()

## 2. PDF of the samples compared with the Gaussian PDF (Equation 9.4)
mu = np.mean(x)
sigma = np.std(x)
print('Mean = %.4f, standard deviation = %.4f' % (mu, sigma))
v = np.linspace(-1.5, 1.5, 1000)
normal_pdf = 1 / (sigma * np.sqrt(2 * np.pi)) * np.exp(-(v - mu)**2 / (2 * sigma**2))
plt.figure()
plt.hist(x, density=True, bins=70, label='Measured')
plt.plot(v, normal_pdf, 'r-', lw=2, label='Analytical')
plt.xlabel('Received signal amplitude')
plt.ylabel('PDF')
plt.grid()
plt.legend()
plt.savefig('awgn_pdf.png', bbox_inches='tight', pad_inches=0.5)
plt.close()

## 3. Average power spectrum: the mean of the spectra of many short blocks
def avg_ps(z, N, fs):
    k = len(z) // N                               # number of blocks
    blocks = z[:k * N].reshape(k, N) * np.hanning(N)
    spec = np.fft.fftshift(np.fft.fft(blocks, axis=1), axes=1)
    ps = np.mean(np.abs(spec)**2, axis=0)
    f = np.fft.fftshift(np.fft.fftfreq(N, d=1 / fs))
    return f, ps

f, ps = avg_ps(x, 1024, fs)
plt.figure()
plt.plot((f + fc) / 1e6, 10 * np.log10(ps))
plt.title('Average power spectrum')
plt.xlabel('Frequency (MHz)')
plt.grid()
plt.savefig('awgn_spectrum.png', bbox_inches='tight', pad_inches=0.5)
plt.close()

## 4. Autocorrelation (Equation 9.3)
m = 500
seg = x[1:m] - np.mean(x[1:m])
corr = np.correlate(seg, seg, 'full')
lag = np.arange(-(len(seg) - 1), len(seg)) / fs * 1e3   # delay in ms
plt.figure()
plt.plot(lag, corr / np.max(corr), label='Measured')
plt.xlabel('Time delay (ms)')
plt.ylabel('Autocorrelation')
plt.grid()
plt.savefig('awgn_autocorrelation.png', bbox_inches='tight', pad_inches=0.5)
plt.close()
```

## Conclusion

The noise captured by the Deep Radio<sup>®</sup> Receiver with no signal present follows the AWGN model closely. Its amplitude has a Gaussian distribution, its power spectrum is nearly flat across the band, and its autocorrelation is zero for every non-zero delay. The departures from the ideal model (the filter roll-off at the band edges, the DC offset, the spurious tones and the coarse 8-bit levels) come from the receiver hardware, and they show where the AWGN model of a real receiver stops being exact.
