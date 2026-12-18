# Experiment 39: 5G NR Waveform Generation and Over-the-Air Transmission

!!! info "From the book"
    Part XII, 5G NR. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To generate a 5G New Radio (NR) downlink waveform with a chosen numerology, bandwidth and resource allocation, examine it in Inspectrum, and transmit it over the air with an SDR.

**Hardware:** Deep Radio<sup>®</sup> Transmitter (or a USRP) for transmission; a second SDR to receive (optional).

**Software:** 5G Signal Generator web application, YESDR Studio, Inspectrum.

## Overview

This experiment builds a 5G NR downlink waveform from first principles. The chosen numerology sets the subcarrier spacing and symbol duration; the number of resource blocks sets the bandwidth; and the configuration list decides which synchronisation signals, control channels and data blocks occupy which resource elements. The waveform is saved as a complex IQ file, examined in Inspectrum and transmitted over the air with an SDR.

## Procedure

### Part A: Generate the signal

1.  Open the terminal and run `start5GSignalGenerator`. (This starts the Flask application `app.py` in the `WebApp5GOnly` folder; you can also run `python3 app.py` there.)

2.  Open the link shown in the terminal (http://localhost:5000). The **5G Signal Generator** page opens (Figure 39.1).

3.  Optionally, use the **PRB Calculator**: enter the number of bits, choose the modulation and click **Calculate PRBs** (Equation 39.5).

4.  Click **Show Related Params** to see the standard combinations of numerology, bandwidth, NRB, FFT size and sample rate.

5.  Set the signal parameters: **Mu** (numerology μ), **NRB** (number of resource blocks), **Guard**, **Total Symbols** (OFDM symbols per frame; 140 is one 10 ms frame at μ = 0), **NFFT** and **Number of frames**.

6.  Enter the list of signals to place in the grid in **Configurations** (see the table below).

7.  Click **Generate**. When the signal is ready, the Status box shows the file name, for example `Success: File saved as IQoutput/20261127124643.iq`, and the **Transmit Over-the-Air** button turns orange.

![5G Signal Generator web page](images/exp39-fig1.webp)

*Figure 39.1: 5G Signal Generator web page*

Each entry of the **Configurations** list is a Python tuple. Synchronisation and broadcast signals (PSS, SSS, PBCH1, SSS+PBCH2, PBCH3) need only the first two values and repeat in every frame. PDCCH and PDSCH need all seven values and appear only in the frame given.

**Fields of a configuration entry**

| **Position** | **Field**             | **Example** | **Meaning**                                                                       |
|:-------------|:----------------------|:------------|:----------------------------------------------------------------------------------|
| 1            | Signal name           | ’PDSCH’     | PSS, SSS, PBCH1, SSS+PBCH2, PBCH3, PDCCH or PDSCH                                 |
| 2            | Starting symbol       | 17          | Index of the first OFDM symbol in the frame (0 to Total Symbols − 1)              |
| 3            | Frame number          | 0           | Frame in which the block appears                                                  |
| 4            | Starting subcarrier   | 300         | First subcarrier, counted from the lowest occupied subcarrier (0 to 12 × NRB − 1) |
| 5            | Number of symbols     | 42          | How many consecutive OFDM symbols the block lasts                                 |
| 6            | Number of subcarriers | 72          | Width of the block in subcarriers (72 = 6 PRBs)                                   |
| 7            | Modulation            | ’qpsk’      | bpsk, qpsk, 8psk, 16qam or 64qam                                                  |

The default configuration `[(’PSS’, 0), (’SSS’, 2), (’PDCCH’, 16, 0, 0, 1, 928, ’qpsk’), (’PDSCH’, 17, 0, 300, 42, 72, ’qpsk’)]` places the PSS in symbol 0 and the SSS in symbol 2, a one-symbol PDCCH across the whole band in symbol 16, and a QPSK PDSCH block of 6 PRBs lasting 42 symbols from symbol 17. Figure 39.2 shows the resulting signal.

### Part B: View the signal in Inspectrum

1.  Open the generated file in Inspectrum from the `WebApp5GOnly` folder:

    ```bash
    $ inspectrum IQoutput/<file name>.iq
    ```

2.  Set the **Sample rate** in Inspectrum. It is *N*~FFT~ × Δf (Equation 39.4) when NFFT = 2048; for other FFT sizes, see the notes at the end of this experiment (with the default settings, use 16.37 MS/s).

3.  Adjust the FFT size, zoom and power range until the synchronisation signals and data blocks are clearly visible, and compare them with your configuration.

![Spectrogram of the signal generated with the default settings](images/exp39-fig2.webp)

*Figure 39.2: Spectrogram of the signal generated with the default settings*

In Figure 39.2, the PSS and SSS occupy 127 subcarriers (about 1.9 MHz) at the centre of the band, the PDCCH fills the whole 9.36 MHz for one symbol, and the PDSCH occupies 72 subcarriers just above the centre for 42 symbols. The rest of the frame is empty.

### Part C: Transmit over the air

1.  Connect the transmitter SDR and its antenna.

2.  On the web page, click **Transmit Over-the-Air**. The application runs `NR_IQ_TX.py` with the generated file.

3.  A YESDR Studio window opens with sliders for the **freq** (100 MHz to 6 GHz, default 700 MHz) and the **gain** (10 to 64 dB, default 40), and plots of the spectrum, waterfall, time signal and constellation. The file is transmitted repeatedly at 15.36 MS/s.

4.  Close the window to stop transmitting.

To use a USRP instead, run `NR_IQ_USRP_TX.py` (default gain 70 dB). First edit the file path in its File Source block, because it points to a fixed file.

### Part D: Receive the signal (optional)

`NR_IQ_RX.py`, `NR_IQ_USRP_RX.py` and the flowgraph `5GNR_IQ_DR_RX.grc` receive at 700 MHz and 15.36 MS/s, display the spectrum and save the samples to a file (for example `/home/ece/Desktop/test9.fc32`; change the path to suit your computer). Open the saved file in Inspectrum and compare it with the transmitted signal. A receiver SDR can sample at only about 2.4 MS/s, so it shows only part of a 9.36 MHz signal.
