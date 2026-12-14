# Experiment 29: 5G NR Downlink Signal Generation

## Aim

To build a 5G New Radio (NR) downlink signal — its resource grid, synchronisation block and data and control channels — with the Deep Radio<sup>®</sup> 5G Signal Generator, to inspect it in the time and frequency domains, and to save it for transmission over the air.

## What you will learn

-   The 5G NR frame structure: numerology, subcarrier spacing, slots and the resource grid

-   What the SSB, PDCCH, PDSCH and DMRS are and where they sit in the grid

-   How the bandwidth and numerology fix the number of resource blocks, the FFT size and the sample rate

-   How a resource grid is turned into an OFDM time-domain signal

-   How to generate, visualise and save a 5G NR waveform with the generator program

**Hardware:** none for generation; the Deep Radio<sup>®</sup> Transmitter (with a USRP-type SDR and Deep Radio<sup>®</sup> Forge) for the optional over-the-air step. **Software:** the `5GSignalGeneratorGui.py` program, which uses the open-source **pyPhyNR** 5G NR toolkit (Python 3 with NumPy, SciPy, Matplotlib and Tkinter).

## Procedure

1.  Open a terminal in the generator folder and start the program:

    ```bash
    $ python3 5GSignalGeneratorGui.py
    ```

2.  In **NR Carrier Configuration**, set **Numerology** to 1 and **Bandwidth** to 10. Check that the program fills in SCS 30 kHz, 24 PRBs, FFT length 512 and Fs 15.36 MSps (Equation 29.3).

3.  Leave the default **TDD Slot Pattern**. Leave **SSB**, **PDCCH** and **PDSCH** enabled with **DMRS** ticked, and the default slots (SSB in slot 0, PDCCH and PDSCH in slots 1 and 2). Set the PDSCH **Modulation** to QPSK.

4.  Click **Select Output Folder** and choose where the files should be saved.

5.  Click **Generate NR Waveform**. The program builds the signal, saves `<timestamp>.iq` and `<timestamp>.fc32`, and opens the time-domain and frequency-domain plots. A message confirms the files were saved.

6.  Click **Show Grid** to see the resource grid. Identify the SSB, PDCCH, PDSCH and DMRS regions using their colours.

7.  Change one parameter at a time and regenerate, watching the grid and the read-out boxes: set the bandwidth to 20 MHz (PRBs rises to 51, FFT to 1024, Fs to 30.72 MSps); change the numerology to 0 (SCS 15 kHz, more slots become one longer slot); change the PDSCH modulation to 64QAM.

8.  To transmit (only with Deep Radio<sup>®</sup> Forge and a USRP connected, and only on a frequency you are authorised to use or in a contained setup), click **Transmit Over-the-Air**. Observe the signal on a receiver running GQRX, as in Experiment 8.

## Conclusion

A 5G NR downlink signal was built from the ground up: the numerology and bandwidth set the resource grid and sample rate, the SSB, PDCCH, PDSCH and DMRS were mapped onto the grid, and the grid was turned into an OFDM waveform. The resource grid, spectrum and time-domain plots show how the standard organises a 5G transmission, and the saved IQ file can be transmitted over the air to test a real receiver. The experiment connects the OFDM of [Experiment 23](exp23-ofdm-transmission-and-spectrum-analysis.md), the cell-search signals of [Experiment 27](exp27-decoding-lte-control-signals.md) and the 5G bands of [Experiment 8](exp08-wideband-spectrum-scanning-and-identification-of-cellular-bands.md) into one complete downlink.
