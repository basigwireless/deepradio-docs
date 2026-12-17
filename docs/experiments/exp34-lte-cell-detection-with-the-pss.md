# Experiment 34: LTE Cell Detection with the PSS

!!! info "From the book"
    Part XI, 4G LTE. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To find an active LTE cell, view its synchronisation signals in a spectrogram, and detect its primary synchronisation signal (PSS) by correlating the received samples with Zadoff–Chu sequences. Experiments [34](exp35-lte-cell-search-pss-sss-and-the-physical-cell-id.md) and [35](exp36-lte-mib-decoding-the-physical-broadcast-channel.md) then find the physical cell ID and decode the master information block live, in YESDR Studio.

## What you will learn

-   How a phone finds and joins an LTE cell

-   The LTE frame and resource grid, and where the synchronisation signals are placed

-   The properties of Zadoff–Chu sequences

-   How cross-correlation detects a known sequence and finds its timing

## Procedure

1.  Search for LTE cells in a band, for example band 5 (downlink 869–894 MHz), with the LTE-Cell-Scanner tool:

    ```bash
    $ CellSearch --freq-start 869e6 --freq-end 894e6
    ```

    ```text
    Examining center frequency 883 MHz ...
    PSS XCORR cost 47.439 s
    Hit num peaks 2
      Detected a FDD cell! At frequency 883 MHz, try 0
        cell ID: 468
         PSS ID: 0
        RX power level: -4.72694 dB
        residual frequency offset: -6954.24 Hz

    Detected the following cells:
    DPX CID A   fc  freq-offset RXPWR C nRB P PR
    FDD 468 2 883M     -6.95k  -4.73 N  25 N one
    ```

    An FDD cell with cell ID 468 was found at 883 MHz. From Equation (34.1), 468 = 3 × 156 + 0, so *N*~ID~^(1)^ = 156 and the PSS ID is *N*~ID~^(2)^ = 0, which corresponds to the root *u* = 25. The cell uses two antenna ports (A = 2), the normal cyclic prefix (C = N) and 25 resource blocks (nRB = 25, a 5 MHz channel). The residual frequency offset of −6.95 kHz is the receiver SDR’s error at 883 MHz (about 7.9 ppm).

2.  View the spectrogram of the cell with the Wi-Guy script:

    ```bash
    $ spectogram_plot -f 883e6 -t .03
    ```

3.  Load or capture the samples in Python. A sample rate of 1.92 MS/s is used because it equals 128 × 15 kHz, so the 128-point FFT grid of LTE fits it exactly:

    ```python
    import numpy as np
    import matplotlib.pyplot as plt
    from scipy.signal import find_peaks

    opt = input('Enter option: 1. From file 2. From SDR: ')
    if opt == '1':
        iq_samples = load_iq('CRFR-883-19-04-2019.dat')
        sample_rate = 1960000          # rate used for this recording
    else:
        sample_rate = 1920000
        iq_samples = read_samples(883e6, sample_rate, 20, 3 * sample_rate)   # read_samples() from the Introduction
    ```

4.  Plot the real part of the first samples to check the signal level:

    ```python
    t_ms = np.arange(1, 3000) / sample_rate / 1e-3
    plt.plot(t_ms, iq_samples.real[1:3000])
    plt.xlabel('Time (ms)'); plt.ylabel('Received signal'); plt.grid(); plt.show()
    ```

5.  Generate the three PSS reference signals with Equations (34.2) to (34.4). The function below follows the 3GPP definition, which skips the removed middle element, and maps the 62 values onto a 128-point FFT grid:

    ```python
    def pss_time(u, N=128):
        n = np.arange(62)
        d = np.exp(-1j * np.pi * u * np.where(n < 31, n*(n+1), (n+1)*(n+2)) / 63)
        D = np.zeros(N, complex)
        D[N-31:] = d[:31]          # subcarriers k = -31 ... -1
        D[1:32] = d[31:]           # subcarriers k = 1 ... 31 (DC left empty)
        return np.fft.ifft(D) * np.sqrt(N)

    roots = {0: 25, 1: 29, 2: 34}                    # N_ID(2) -> u
    refs = {nid: pss_time(u) for nid, u in roots.items()}
    ```

6.  Check the autocorrelation of one reference signal:

    ```python
    s = refs[0]
    ac = np.correlate(s, s, 'full')                 # numpy conjugates the 2nd argument
    plt.plot(np.abs(ac) / np.abs(ac).max())
    plt.xlabel('delay index'); plt.ylabel('correlation'); plt.grid(); plt.show()
    ```

7.  Correlate the received samples with each reference (Equation 34.6) and find the peaks:

    ```python
    fs = sample_rate
    x = iq_samples[:int(0.02 * fs)]                 # 20 ms = four PSS periods
    for nid, s in refs.items():
        y = np.abs(np.correlate(x, s, 'valid'))**2
        pk, _ = find_peaks(y, height=0.5 * y.max(), distance=int(4e-3 * fs))
        print(f'N_ID2 = {nid}: peak {y.max():.1f}, spacing (ms) {np.diff(pk) / fs * 1e3}')
        plt.plot(y, label=f'N_ID2 = {nid}')
    plt.xlabel('delay index'); plt.ylabel('correlation'); plt.legend(); plt.show()
    ```

    The correct root gives the largest peaks, spaced 5 ms (9,600 samples at 1.92 MS/s) apart. If the frequency offset is large, multiply `x` by `np.exp(-2j*np.pi*f_off*np.arange(len(x))/fs)` with the offset reported by CellSearch before correlating.

### Notes on the original Wi-Guy script

-   The original script built a 64-point reference from the length-63 sequence, keeping its middle element (`zc[31:63]`). With 64 points, the reference corresponds to a sample rate of 64 × 15 kHz = 0.96 MS/s, while the recording is at 1.96 MS/s, so the reference is about half as long in time as the received PSS. Both effects reduce the correlation peak, which explains why the peaks in Figure 34.7 are not exactly 5 ms apart. The function above corrects both.

-   The original peak-detection loop iterated over `corr25a`, a variable that is never defined; it should use the correlation just computed (`corr34a`). It also used a fixed threshold of 3, which depends on the gain; a threshold relative to the maximum, as above, is more robust.

-   The sequences in the original script come from `zcsequence(u, 63)` in the scikit-commpy package (`from commpy import sequences as cs`). The function above computes them directly, so the package is not needed.

## Conclusion

An LTE FDD cell was found at 883 MHz with cell ID 468. The synchronisation signals were seen every 5 ms in the spectrogram, and the PSS was detected by correlating the received samples with Zadoff–Chu reference signals. The CAZAC property of the ZC sequence gives the sharp correlation peak that a phone uses to find the cell timing and the first part of its identity.
