# Experiment 13: Decoding Commercial FM Signals: PSD and Decimation

## Aim

To capture a commercial FM broadcast station, examine its power spectral density (PSD) before and after decimation, and demodulate it to an audio file with Python.

## What you will learn

-   How to estimate the PSD of IQ samples with Welch’s method

-   How decimation and its anti-aliasing filter change the spectrum

-   How FM is demodulated by differentiating the phase

-   How to write the demodulated audio to a WAV file

## Procedure

1.  Choose a local FM station. The example uses a recording of a station at 93.5 MHz.

2.  Load the samples from a file, or capture them from the SDR. Note that the tuned frequency must be the station frequency:

    ```python
    import numpy as np
    import matplotlib.pyplot as plt
    from scipy import signal
    from scipy.io import wavfile
    from numpy.fft import fftshift

    opt = input('Enter option: 1. From file 2. From SDR: ')
    if opt == '1':
        iq_samples = load_iq('new_CRFR-93-5M-FM-11-04-2019.dat')
        sample_rate = 2400000
    elif opt == '2':
        sample_rate = 2400000
        iq_samples = read_samples(93.5e6, sample_rate, 20, 3 * sample_rate)   # tuned to the FM station
    else:
        print('Wrong input')
    ```

    In the original script the test `opt is "1"` compares object identity, not value, and only works by chance; use `==`. The original SDR option also tuned to 883 MHz, an LTE frequency, which must be changed to the station frequency.

3.  Plot the PSD before decimation:

    ```python
    f_bd, Pxx_bd = signal.welch(iq_samples, sample_rate, detrend=lambda x: x,
                                 return_onesided=False)
    f_bd, Pxx_bd = fftshift(f_bd), fftshift(Pxx_bd)
    plt.semilogy(f_bd/1e3, Pxx_bd)
    plt.xlabel('f [kHz]'); plt.ylabel('PSD [Power/Hz]'); plt.grid()
    plt.title('Before decimation')
    plt.xlim(-sample_rate/2e3, sample_rate/2e3)
    plt.savefig('fmplot1.pdf', bbox_inches='tight'); plt.show()
    ```

    `detrend=lambda x: x` turns off the default removal of the mean from each segment, so the DC component remains visible. For complex input, `welch` returns the two-sided spectrum, and `fftshift` puts 0 Hz in the centre.

4.  Decimate by 10 and plot the PSD again:

    ```python
    sample_rate_fm = 240000
    iq_comercial = signal.decimate(iq_samples, sample_rate // sample_rate_fm)

    f_ad, Pxx_ad = signal.welch(iq_comercial, sample_rate_fm, detrend=lambda x: x,
                                 return_onesided=False)
    f_ad, Pxx_ad = fftshift(f_ad), fftshift(Pxx_ad)
    plt.semilogy(f_ad/1e3, Pxx_ad)
    plt.xlabel('f [kHz]'); plt.ylabel('PSD [Power/Hz]'); plt.grid()
    plt.title('After decimation')
    plt.xlim(-sample_rate_fm/2e3, sample_rate_fm/2e3)
    plt.savefig('fmplot2_psd.pdf', bbox_inches='tight'); plt.show()
    ```

5.  Demodulate (Equations 13.2 and 30.3), decimate to the audio rate and write the WAV file:

    ```python
    angle_comercial = np.unwrap(np.angle(iq_comercial))
    demodulated_comercial = np.diff(angle_comercial)

    audio_rate = 48000
    audio_comercial = signal.decimate(demodulated_comercial,
                                      sample_rate_fm // audio_rate, zero_phase=True)
    audio_comercial = audio_comercial / np.max(np.abs(audio_comercial))
    wavfile.write('demodulated_FM.wav', rate=audio_rate,
                  data=np.int16(0.9 * 32767 * audio_comercial))
    ```

    The original script scaled the audio by a fixed factor of 10^4^, which can clip loud passages; normalising to the peak avoids this. Adding the de-emphasis filter from [Experiment 12](exp12-fm-demodulation.md) before writing the file makes the audio sound natural.

6.  Play `demodulated_FM.wav` and listen to the station.

## Conclusion

The PSD shows what the SDR captures and why decimation is useful: the wanted station occupies less than a tenth of the captured band. After decimation with an anti-aliasing filter, FM demodulation by phase differentiation recovers the audio with simple NumPy operations.
