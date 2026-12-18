# Experiment 6: Spectrograms and the Time–Frequency Trade-off

!!! info "From the book"
    Part III, Signal Fundamentals. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To display recorded IQ signals as spectrograms with Inspectrum, to understand the trade-off between time and frequency resolution, and to measure the bandwidth, duration and symbol rate of real signals.

**Hardware:** Deep Radio<sup>®</sup> Receiver (to make recordings). **Software:** Inspectrum, `rx_sdr` (optional).

## Overview

Inspectrum is a graphical tool for analysing IQ recordings from software-defined radios. It shows the signal as a spectrogram, in which time runs across the screen, frequency runs up the screen and colour shows power. The FFT size controls the balance between time and frequency resolution. Cursors measure durations and symbol rates, and derived plots show the amplitude, frequency or phase of a selected signal over time.

## Procedure

### Part A: Obtain an IQ recording

Use any of these sources, and note the centre frequency and sample rate:

-   Record with the receiver SDR from the terminal. For example, 10 s of an FM station at 98.3 MHz and 2.4 MS/s (use the `.cu8` extension so Inspectrum reads it correctly):

    ```bash
    $ rx_sdr -f 98300000 -s 2400000 -n 24000000 fm_98M3.cu8
    ```

-   Record with GQRX ([Experiment 5](exp05-spectrum-monitoring-and-wideband-scanning-50-mhz-6-ghz.md), Part D). The `.raw` file name contains the frequency and sample rate.

-   Use a 5G NR file generated in [Experiment 39](exp39-5g-nr-waveform-generation-and-over-the-air-transmission.md) (`IQoutput/<file>.iq`).

### Part B: Open the file

1.  Open the terminal and run the command `startWiGuy`. The **WiGuy Launcher** window appears.

2.  Click the **Inspectrum** button. The Inspectrum window opens (Figure 6.2).

3.  Click **Open file…** and select the recording.

4.  Type the recording’s sample rate in **Sample rate** (for example `2400000`) and press Enter. The time and frequency scales are only correct after this.

![WiGuy Launcher with the Inspectrum window open](images/exp06-fig1.webp)

*Figure 6.2: WiGuy Launcher with the Inspectrum window open*

### Part C: Adjust the display

**Inspectrum controls**

| **Control**             | **Use**                                                                                       |
|:------------------------|:----------------------------------------------------------------------------------------------|
| FFT size                | Sets the frequency and time resolution (Equation 6.3)                                         |
| Zoom                    | Stretches the time axis to show short events in detail                                        |
| Power max / Power min   | Set the strongest and weakest powers shown in colour; raise Power min to hide the noise floor |
| Scales                  | Shows the time and frequency axes                                                             |
| Enable cursors, Symbols | Mark a stretch of signal and measure its duration and symbol rate                             |
| Scroll bar, mouse wheel | Move through the recording; Ctrl + wheel changes the zoom                                     |

1.  Adjust **Power max** and **Power min** until the signals stand out clearly from the background noise.

2.  Change **FFT size** and **Zoom** and observe how the picture changes (compare with Figure 6.1).

### Part D: Measure duration and symbol rate

1.  Tick **Enable cursors**. Two vertical cursors appear on the spectrogram.

2.  Drag the cursors to the start and end of a burst, or of a stretch of symbols. **Period** shows the time between the cursors and **Rate** its inverse.

3.  Set **Symbols** to the number of symbols between the cursors. Inspectrum then shows the **Symbol rate** and **Symbol period** (Equation 6.4). Adjust the cursors until the symbol boundaries line up with the changes in the signal.

### Part E: Derived plots

1.  Drag the horizontal tuner lines on the spectrogram so that they enclose one signal.

2.  Right-click on the spectrogram and choose **Add derived plot**, then **Amplitude**, **Frequency**, **Phase** or **IQ**. The plot shows that quantity for the selected signal over time: an amplitude plot reveals on-off keying and bursts, a frequency plot reveals FSK, and a phase plot reveals PSK.

### Tasks

1.  **Resolution trade-off.** Open any recording and set the FFT size to its smallest and largest values. Describe what becomes clearer and what becomes blurred in each case.

2.  **FM broadcast.** Record an FM station as in Part A. Measure the width of the station on the spectrogram and compare it with Carson’s rule (about 200 kHz; see [Experiment 13](exp13-fm-transmission-and-reception.md)).

3.  **GSM bursts.** Record 2 s at a GSM-900 downlink frequency (935–960 MHz). Zoom in and use the cursors to measure the duration of a burst (one GSM time slot is 0.577 ms).

4.  **5G NR frame.** Open a file from [Experiment 39](exp39-5g-nr-waveform-generation-and-over-the-air-transmission.md) with the correct sample rate. Identify the PSS, SSS, PDCCH and PDSCH and check their positions against the configuration.

5.  **Symbol rate.** Record the BPSK or QPSK signal transmitted by the Deep Radio<sup>®</sup> at 810 MHz. Add an amplitude or phase plot and use the cursors to measure the symbol rate.

**Observations**

| **Recording** | **Centre frequency** | **Sample rate** | **FFT size** | **Bandwidth** | **Burst / symbol duration** | **Symbol rate** |
|:--------------|:---------------------|:----------------|:-------------|:--------------|:----------------------------|:----------------|
|               |                      |                 |              |               |                             |                 |
|               |                      |                 |              |               |                             |                 |
|               |                      |                 |              |               |                             |                 |
|               |                      |                 |              |               |                             |                 |
