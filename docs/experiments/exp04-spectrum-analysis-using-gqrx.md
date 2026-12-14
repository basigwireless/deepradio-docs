# Experiment 4: Spectrum Analysis using GQRX

## Aim

To monitor the radio spectrum in real time with GQRX and a receiver SDR, to listen to broadcast signals, and to measure signal bandwidth, signal-to-noise ratio and the receiver’s frequency error.

**Hardware:** Deep Radio<sup>®</sup> Receiver with antenna. **Software:** GQRX.

## Procedure

### Part A: Configure the receiver SDR (first time only)

1.  Connect the antenna and the receiver SDR. Open the terminal and run `startWiGuy`, then click **Spectrum Analyzer (GQRX)** (Figure 4.1).

2.  If the window title shows `file=/path/to/your/file…`, GQRX is not yet using the receiver SDR. Click the **Configure I/O devices** button (2 in Figure 4.2).

3.  In **Device**, select the receiver SDR device. Set **Input rate** to 2400000, **Decimation** to None and **Bandwidth** to 0 (automatic), and click **OK**.

<figure markdown>
![GQRX opened from the WiGuy Launcher](images/exp04-fig1.webp)
<figcaption>Figure 4.1: GQRX opened from the WiGuy Launcher</figcaption>
</figure>

### Part B: Start the receiver and tune

<figure markdown>
![Main parts of the GQRX window](images/exp04-fig2.webp)
<figcaption>Figure 4.2: Main parts of the GQRX window</figcaption>
</figure>

**Parts of the GQRX window (Figure 4.2)**

| **No.** | **Part**                             | **Use**                                                                           |
|:--------|:-------------------------------------|:----------------------------------------------------------------------------------|
|         | Start DSP                            | Starts and stops reception                                                        |
|         | Configure I/O devices                | Selects the SDR, sample rate and audio output                                     |
|         | Frequency display                    | Tuned frequency; point at a digit and turn the mouse wheel, or type a new value   |
|         | Spectrum (panadapter)                | Power against frequency; click a signal to move the receiver filter to it         |
|         | Waterfall                            | Spectrum history; time runs downwards and colour shows power                      |
|         | Receiver Options                     | Filter offset, hardware frequency, filter width, mode, AGC and squelch            |
|         | Input controls and FFT Settings tabs | Gain, frequency correction and DC removal; FFT size, averaging and display ranges |
|         | Audio                                | Volume, mute and recording of the demodulated audio                               |

1.  Click **Start DSP** (1). The spectrum and waterfall begin to move.

2.  Set the frequency in the frequency display (3), for example to a local FM station.

3.  In **Input controls** (7), raise the gain until signals stand clearly above the noise, but stop before false signals appear.

4.  In **FFT Settings** (7), set the FFT size (for example 8192) and averaging, and adjust the dB ranges so that both the noise floor and the strongest signals are visible.

### Part C: Listen to an FM station

1.  Click the centre of an FM station in the spectrum (4).

2.  In **Receiver Options** (6), set **Mode** to **WFM (stereo)** and **Filter width** to **Normal**.

3.  Adjust the volume in the **Audio** panel (8). Use **Rec** to save the audio as a WAV file.

### Part D: Record IQ samples for Inspectrum

1.  Choose **Tools → I/Q recorder**, select a folder and click **Rec**. Click it again to stop.

2.  The recording is saved as a `.raw` file of 32-bit complex samples. Its name contains the centre frequency and sample rate, which are needed to open it in Inspectrum ([Experiment 6](exp06-time-frequency-analysis-using-inspectrum.md)).

## Tasks

1.  **FM band.** Tune across 88–108 MHz and list the stations you can see. Measure the bandwidth of one strong station from the spectrum and compare it with Carson’s rule ([Experiment 12](exp12-fm-demodulation.md)).

2.  **Gain and SNR.** For one station, read the signal peak and the noise floor at three gain settings. Calculate the SNR (Equation 4.3) and find the gain that gives the best SNR without overload.

3.  **Frequency error.** Tune to a station whose frequency you know exactly and measure how far its centre appears from that frequency. Calculate the error in ppm (Equation 4.4), enter it in **Freq. correction** and check that the station is now centred.

4.  **GSM bursts.** Look at the GSM-900 downlink band (935–960 MHz). Observe the 200 kHz-wide carriers and their bursty pattern in the waterfall.

5.  **Deep Radio<sup>®</sup> signals.** Transmit BPSK and then QPSK from the Deep Radio<sup>®</sup> at 810 MHz. Compare their spectra and measure their bandwidths.

6.  **Aircraft band (optional).** Listen in AM mode between 118 and 137 MHz and note how the signals appear only while someone is speaking.

Observe and listen only to broadcast, amateur and test signals; listening to or decoding private communications is not permitted.

**Observations**

| **Signal** | **Frequency** | **Mode** | **Gain** | **Peak (dBFS)** | **Noise floor (dBFS)** | **SNR (dB)** | **Bandwidth** |
|:-----------|:--------------|:---------|:---------|:----------------|:-----------------------|:-------------|:--------------|
|            |               |          |          |                 |                        |              |               |
|            |               |          |          |                 |                        |              |               |
|            |               |          |          |                 |                        |              |               |
|            |               |          |          |                 |                        |              |               |

## Description

GQRX is a software-defined radio receiver and spectrum analyser. With the receiver SDR it shows up to 2.4 MHz of spectrum at a time as a live spectrum and a waterfall, and it demodulates AM, FM, SSB and CW signals. Its controls for gain, FFT size, frequency correction and recording make it a convenient tool for surveying the radio environment, measuring signals and making IQ recordings for later analysis.
