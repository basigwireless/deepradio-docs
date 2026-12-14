# Experiment 23: OFDM Transmission and Spectrum Analysis

## Aim

To generate an OFDM signal with a chosen set of active subcarriers using the Deep Radio<sup>®</sup> OFDM Transmitter program, transmit it over the air, and verify the frequencies of the enabled subcarriers with GQRX at the receiver. The receiver only observes the spectrum; it does not demodulate the signal.

## What you will learn

-   How an OFDM symbol is built with the IFFT and a cyclic prefix

-   How the sample rate and FFT size set the subcarrier spacing and the symbol duration

-   How a subcarrier index maps to an IFFT bin and to a radio frequency

-   What the spectrum of an OFDM subcarrier looks like, and why the modulation does not change it

-   How the transmitter program builds the signal and streams it to the SDR

-   How to measure the enabled subcarriers with GQRX

**Hardware:** Deep Radio<sup>®</sup> Transmitter and Deep Radio<sup>®</sup> Receiver with their antennas. **Software:** `ofdmTrxGui.py` (Python 3 with NumPy, Tkinter and SoapySDR) on the transmitter; GQRX on the receiver.

## Procedure

### Part A: OFDM transmission

1.  On the Deep Radio<sup>®</sup> Transmitter, open a terminal (or log in over SSH as described in the Lab Setup chapter) and go to the folder that contains `ofdmTrxGui.py`.

2.  Check that the SDR is detected and note its driver name:

    ```bash
    $ SoapySDRUtil --find
    ```

3.  Start the program:

    ```bash
    $ python3 ofdmTrxGui.py
    ```

4.  Leave the default settings: Sampling Rate `1e6`, Carrier Frequency `700e6`, TX Gain `60`, CP Length `16`, Subcarrier Indices `-24,-5,6,20` and Modulation QPSK.

5.  Click **Start Transmission**. The status changes to TRANSMITTING and the information panel lists the four subcarriers with their frequencies (Figure 23.3 in the book). Copy these frequencies into the predicted columns of the observation table.

### Part B: Observing the spectrum with GQRX

1.  On the Deep Radio<sup>®</sup> Receiver, open GQRX. In **Configure I/O devices**, select the receiver SDR and set the **Input rate** to 2400000 (2.4 MS/s). This shows ±1.2 MHz, which covers all subcarriers.

2.  Set the frequency to **700.000 MHz**.

3.  In **Input controls**, switch off hardware AGC and set the gain manually (start around 20 to 30 dB). If you measured the ppm error of the receiver SDR in [Experiment 26](exp26-decoding-gsm-control-signals.md), enter it in **Freq. correction**.

4.  In **FFT Settings**, set the **FFT size** to 32768 (a resolution of about 73 Hz at 2.4 MS/s) and increase **Averaging** to smooth the display. Peak hold can help to see the subcarrier shapes.

5.  No demodulation is needed: the mode can be left at any setting, and the audio can be muted.

6.  Zoom in on the ±500 kHz around 700 MHz. Four peaks should be visible, at the frequencies listed by the transmitter program, with continuous vertical lines in the waterfall.

7.  Move the cursor to the top of each peak and read its frequency. Enter the values in the observation table and calculate the differences from the predicted values.

8.  Optionally, tune GQRX to 699.8 MHz. The receiver’s own DC spike moves to 699.8 MHz, while the transmitter’s carrier leakage stays at 700 MHz. This shows which features belong to the transmitter and which to the receiver.

**Observation table**

| **Subcarrier k** | **Predicted offset (kHz)** | **Predicted f~k~** **(MHz)** | **Measured f~k~** **(MHz)** | **Difference (kHz)** |
|:-----------------|:---------------------------|:-----------------------------|:----------------------------|:---------------------|
| −24              | −375.000                   |                              |                             |                      |
| −5               | −78.125                    |                              |                             |                      |
| +6               | +93.750                    |                              |                             |                      |
| +20              | +312.500                   |                              |                             |                      |

### Part C: Analysis tasks

Press **Stop Transmission** before changing any setting, then press **Start Transmission** again and observe GQRX.

1.  **Change the subcarriers.** Enter your own set, for example `-30,-15,10,25`. Calculate the expected frequencies with Equation (23.7) in the book before starting, then check them in GQRX.

2.  **Change the modulation.** Transmit the same subcarriers with BPSK, 16QAM and 64QAM. The spectrum should look the same each time (see the Theory).

3.  **Change the CP length.** Try 0, 16 and 32 samples. Zoom in on one subcarrier: the main lobe is 2/*T*~s~ wide, so it should be 31.25, 25 and 20.8 kHz wide respectively.

4.  **Change the sample rate.** Set 2e6. The subcarrier spacing doubles to 31.25 kHz, so every subcarrier moves twice as far from the carrier.

5.  **Fill a block.** Switch on all subcarriers from −26 to 26 except 0, and compare the result with Figure 23.4 in the book(c). The list can be printed with:

    ```bash
    $ python3 -c "print(','.join(str(k) for k in range(-26, 27) if k))"
    ```

6.  **Test the limits.** Enter `0` and note the error message. Then enter `40` and find out where the subcarrier appears (Equation 23.6).

7.  **Change the gain.** Lower and raise the TX gain and watch the level of the peaks and of the floor between them. At very high gain, distortion in the transmitter raises the floor around the subcarriers.

8.  **Measure the frequency error.** If all peaks are shifted from their predicted values by the same amount, that is the frequency error of the receiver SDR (and of the transmitter). Express it in ppm with Equation (26.4) in the book.

## Conclusion

An OFDM signal was generated with the IFFT and a cyclic prefix, transmitted over the air, and analysed with GQRX without demodulation. The enabled subcarriers appeared at *f*~c~ + *k*Δ*f* with Δ*f* = *f*~s~/*N*, each with a sinc-shaped spectrum whose width is set by the total symbol duration. The spectrum shows which subcarriers are in use, but not which modulation they carry.
