# Experiment 10: Verification of the Rayleigh Fading Channel Model

## Aim

To capture real signals from a cellular base station with the receiver SDR and compare the distribution and autocorrelation of the received envelope with the Rayleigh fading model.

## What you will learn

-   How multipath propagation and user motion cause small-scale fading and Doppler shift

-   How the Rayleigh distribution of the received envelope follows from the central limit theorem

-   How to estimate the Rayleigh scale parameter from received samples

-   How to compare measured and theoretical PDFs and autocorrelation functions

## Procedure

1.  Find an active GSM channel near you, for example with `kal -s GSM900` (see [Experiment 26](exp26-decoding-gsm-control-signals.md)). This experiment uses 938.8 MHz, an active GSM-900 channel. A GSM carrier is a good choice because its broadcast channel transmits continuously.

2.  Capture samples, either with the command-line tool and save them to a file:

    ```bash
    $ rx_sdr -f 938800000 -g 20 -s 2400000 -n 24000000 capture.dat
    ```

    Here `-f` is the centre frequency in hertz, `-g` the gain in dB, `-s` the sample rate and `-n` the number of samples (24,000,000 samples at 2.4 MS/s is 10 seconds). Or read the samples directly in Python, as shown in the Introduction.

3.  Import the libraries and load the samples:

    ```python
    import numpy as np
    import matplotlib
    matplotlib.use('Agg')            # save plots to files without a display
    import matplotlib.pyplot as plt
    from scipy.stats import rayleigh
    import scipy.special as sp

    sample_rate = 2.4e6
    fc = 938.8e6
    iq_samples = load_iq('capture.dat')   # load_iq() from the Introduction
    ```

4.  Plot the received amplitude over about 1 ms:

    ```python
    sam = 2500
    t_ms = np.arange(1, sam) / sample_rate / 1e-3
    plt.plot(t_ms, np.abs(iq_samples[1:sam]))
    plt.xlabel('Time (ms)'); plt.ylabel('Received signal amplitude'); plt.grid()
    plt.savefig('Exp16_Received_Signal.png', bbox_inches='tight'); plt.close()
    ```

5.  Estimate σ with Equation (10.10) in the book and compare the histogram of the envelope with the Rayleigh PDF:

    ```python
    r = np.abs(iq_samples)
    sig = np.sqrt(np.sum(r**2) / (2 * len(r)))      # Equation (10.10) in the book

    plt.hist(r, density=True, histtype='stepfilled', alpha=0.2, bins=100,
             label='Measured', color='red')
    x = np.linspace(0.0001, 2, 1000)
    plt.plot(x, rayleigh(scale=sig).pdf(x), 'k-', lw=2, label='Analytical')
    plt.xlabel('Received signal amplitude'); plt.ylabel('PDF'); plt.legend()
    plt.savefig('Exp16_Rayleigh_PDF.png', bbox_inches='tight'); plt.close()
    ```

    The loop in the original Wi-Guy script, which adds `r[j]*r[j]` one sample at a time, computes the same sum; `np.sum(r**2)` does it in one vectorised step. SciPy’s `rayleigh(scale=sig)` uses the first form of Equation (10.8) in the book.

6.  Compare the autocorrelation with Equation (10.11) in the book. The fading changes on a scale of milliseconds, so first reduce the envelope to a low rate (2 kS/s here) and use a capture of several seconds:

    ```python
    v = 20                      # receiver speed, m/s
    c = 3e8
    fm = fc * v / c             # maximum Doppler shift, Equation (10.2) in the book

    D = 1200                                       # 2.4 MS/s -> 2 kS/s
    env = np.abs(iq_samples[:len(iq_samples)//D*D]).reshape(-1, D).mean(axis=1)
    g = env - env.mean()
    lags = np.arange(0, 160)                       # 0 ... 80 ms
    ac = np.array([np.mean(g[:len(g)-k] * g[k:]) for k in lags])
    ac = ac / ac[0]

    tau = lags / (sample_rate / D)                 # seconds
    plt.plot(tau*1e3, sp.j0(2*np.pi*fm*tau), 'k-', label='Analytical')
    plt.plot(tau*1e3, ac, label='Measured')
    plt.xlabel('Time delay (ms)'); plt.ylabel('Autocorrelation'); plt.grid(); plt.legend()
    plt.savefig('Exp16_Autocorrelation.png', bbox_inches='tight'); plt.close()
    ```

    The measured curve only follows *J*~0~ when the receiver (or the scatterers around it) is actually moving. Record while walking with the antenna, or in a moving vehicle, and set `v` to the actual speed.

## Conclusion

Samples were captured from a GSM-900 base station at *f*~c~ = 938.8 MHz with a sampling rate of 2.4 MS/s. The received amplitude clearly shows the GSM slot structure. Its distribution has the shape predicted by the multipath model, and the comparison with the Rayleigh curve shows how a dominant path pushes the measured distribution towards the Rician model. The autocorrelation must be measured over time spans comparable to the coherence time, and with a moving receiver, to verify the *J*~0~ model.
