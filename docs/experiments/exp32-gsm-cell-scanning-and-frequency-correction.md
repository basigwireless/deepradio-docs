# Experiment 32: GSM Cell Scanning and Frequency Correction

!!! info "From the book"
    Part IX, 2G GSM. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To scan the GSM-900 band for active base stations, measure the frequency error of the receiver SDR from the frequency correction bursts, and list the identities of the cells received.

## What you will learn

-   How GSM divides spectrum and time among users (FDMA and TDMA)

-   How ARFCN channel numbers map to frequencies

-   Why the frequency correction burst is a pure tone and how it is used for synchronisation

-   How to measure and correct the SDR’s frequency error in ppm

## Procedure

1.  Scan the GSM-900 band for base stations with Kalibrate (`kal`). To scan other bands, use GSM850, EGSM, DCS or PCS instead of GSM900:

    ```bash
    $ kal -s GSM900
    ```

    ```text
    Exact sample rate is: 270833.002142 Hz
    kal: Scanning for GSM-900 base stations.
    GSM-900:
        chan: 19 (938.8MHz - 22.961kHz)   power: 917684.91
        chan: 22 (939.4MHz - 22.890kHz)   power: 719171.39
        chan: 24 (939.8MHz - 22.984kHz)   power: 1870054.92
        chan: 30 (941.0MHz - 23.029kHz)   power: 1911118.10
        chan: 67 (948.4MHz - 23.097kHz)   power: 1452208.33
    ```

    Each line gives the ARFCN, its downlink frequency, the measured offset of the FCCH tone and the received power. All channels show almost the same offset (about −23 kHz), which confirms that the error comes from the SDR, not from the base stations.

2.  Plot the time signal, spectrum and spectrogram of the band with the Wi-Guy script:

    ```bash
    $ gsm_scan_plot 938.8e6
    ```

3.  Measure the frequency error accurately on one strong channel:

    ```bash
    $ kal -c 30
    ```

    ```text
    Using GSM-900 channel 30 (941.0MHz)
    average         [min, max]      (range, stddev)
    - 23.046kHz     [-23067, -23024]    (42, 11.539071)
    overruns: 0
    not found: 2
    average absolute error: 24.491 ppm
    ```

    Note the *average absolute error*. Here it is about 25 ppm, which agrees with Equation (32.4): 23.046 kHz / 941.0 MHz × 10^6^ = 24.5 ppm.

4.  Scan for cells with gr-gsm, giving it the ppm correction so that it can lock to the channels:

    ```bash
    $ grgsm_scanner -p 25
    ```

    ```text
    ARFCN:  19, Freq: 938.8M, CID:  8352, LAC: 3115, MCC: 404, MNC: 40, Pwr: -31
    ARFCN:  22, Freq: 939.4M, CID:  4992, LAC: 3115, MCC: 404, MNC: 40, Pwr: -27
    ARFCN:  24, Freq: 939.8M, CID:  8353, LAC: 3115, MCC: 404, MNC: 40, Pwr: -36
    ARFCN:  27, Freq: 940.4M, CID:     0, LAC: 7026, MCC: 404, MNC: 40, Pwr: -41
    ARFCN:  28, Freq: 940.6M, CID:  4993, LAC: 3115, MCC: 404, MNC: 40, Pwr: -41
    ARFCN:  30, Freq: 941.0M, CID:  8351, LAC: 3115, MCC: 404, MNC: 40, Pwr: -27
    ARFCN:  66, Freq: 948.2M, CID: 28071, LAC: 2319, MCC: 404, MNC: 64, Pwr: -38
    ARFCN:  67, Freq: 948.4M, CID: 28091, LAC: 2319, MCC: 404, MNC: 64, Pwr: -27
    ```

    gr-gsm decodes the system information of each cell. CID is the cell identity, LAC the location area code, MCC the mobile country code (404 is India) and MNC the mobile network code, which identifies the operator. Two operators are visible here (MNC 40 and 64).

5.  Optionally, detect the FCCH yourself in Python. The example below estimates the instantaneous frequency of the captured signal and looks for stretches of about 0.5 ms where it stays constant near 67.7 kHz:

    ```python
    import numpy as np
    from scipy.signal import firwin, lfilter

    fs, fc = 1.0e6, 941.0e6
    x = read_samples(fc, fs, 30, 512 * 1024)       # about 0.5 s; read_samples() from the Introduction

    x = lfilter(firwin(101, 120e3, fs=fs), 1, x)    # keep this 200 kHz channel
    f_inst = np.angle(x[1:] * np.conj(x[:-1])) * fs / (2 * np.pi)   # Hz
    L = int(500e-6 * fs)                            # 0.5 ms window
    k = np.ones(L) / L
    f_mean = np.convolve(f_inst, k, 'valid')
    f_std = np.sqrt(np.maximum(np.convolve(f_inst**2, k, 'valid') - f_mean**2, 0))

    cand = np.where((f_std < 10e3) & (np.abs(f_mean - 67.708e3) < 40e3))[0]
    if len(cand):
        fo = np.median(f_mean[cand]) - 67.708e3
        print(f'Offset {fo/1e3:.2f} kHz = {fo/fc*1e6:.1f} ppm')
        starts = cand[np.r_[True, np.diff(cand) > L]]
        print('FCCH spacing (ms):', np.round(np.diff(starts) / fs * 1e3, 2))
    ```

    The spacing between detected bursts should be close to 46.15 ms, with an occasional 50.8 ms gap, as explained in the Theory. At low signal levels the instantaneous frequency is noisy; increase the gain or relax the `f_std` limit.

## Conclusion

The GSM-900 band was scanned and several active carriers from two operators were found. The frequency correction burst, a pure tone 67.7 kHz above each carrier, gave the frequency error of the receiver SDR as about 25 ppm (23 kHz at 941 MHz). With this correction, gr-gsm decoded the identities of the cells.
