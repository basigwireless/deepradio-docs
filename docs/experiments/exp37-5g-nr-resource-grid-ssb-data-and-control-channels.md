# Experiment 37: 5G NR Resource Grid: SSB, Data and Control Channels

!!! info "From the book"
    Part XII, 5G NR. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To build a 5G New Radio (NR) downlink signal — its resource grid, synchronisation block and data and control channels — with the Deep Radio<sup>®</sup> 5G Signal Generator, to inspect it in the time and frequency domains, and to save it for transmission over the air. Experiments [38](exp38-5g-nr-cell-search-pss-sss-and-the-physical-cell-id.md) and [39](exp39-5g-nr-mib-decoding-the-physical-broadcast-channel.md) then build the same downlink in YESDR Studio and receive it with the Deep Radio<sup>®</sup> Receiver, as a phone does.

## What you will learn

-   The 5G NR frame structure: numerology, subcarrier spacing, slots and the resource grid

-   What the SSB, PDCCH, PDSCH and DMRS are and where they sit in the grid

-   How the bandwidth and numerology fix the number of resource blocks, the FFT size and the sample rate

-   How a resource grid is turned into an OFDM time-domain signal

-   How to generate, visualise and save a 5G NR waveform with the generator program

**Hardware:** none for generation; the Deep Radio<sup>®</sup> Transmitter (with a USRP-type SDR and YESDR Studio) for the optional over-the-air step. **Software:** the `5GSignalGeneratorGui.py` program, which uses the open-source **pyPhyNR** 5G NR toolkit (Python 3 with NumPy, SciPy, Matplotlib and Tkinter).

## The 5G Signal Generator program

Figure 37.2 shows what the program does. It builds the resource grid, maps the SSB, PDCCH, PDSCH and DMRS onto it, turns the grid into an OFDM time-domain signal (one IFFT and cyclic prefix per symbol, as in [Experiment 23](exp23-ofdm-fundamentals-subcarriers-ifft-and-cyclic-prefix.md)), and then saves, plots or transmits the result. The physical-layer work is done by the open-source **pyPhyNR** toolkit; the generator and its window are the Deep Radio<sup>®</sup> front end to it.

![The 5G NR signal-generation chain](images/exp37-fig1.webp)

*Figure 37.2: The 5G NR signal-generation chain*

### The graphical interface

Figure 37.3 shows the program window. It is organised in sections that match the parts of the signal.

![The 5G NR Signal Generator window](images/exp37-fig2.webp)

*Figure 37.3: The 5G NR Signal Generator window*

**Sections of the 5G NR Signal Generator window**

| **Section**              | **Fields**                                                          | **Meaning**                                                                                                                                                     |
|:-------------------------|:--------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| NR Carrier Configuration | Numerology (μ), Bandwidth                                           | Choose μ and the channel bandwidth. The program fills in the SCS, number of PRBs, FFT length and sample rate automatically from Table 37.1 and Equation (37.3). |
| TDD Slot Pattern         | the 20-slot list                                                    | Which slots are downlink (0), uplink (1) or special (2).                                                                                                        |
| SSB                      | Enable, Power, Slots                                                | Add the synchronisation block, with a power boost, in the chosen slots (usually slot 0).                                                                        |
| PDCCH (CORESET #0)       | Enable, Start/Num RB, Start/Num Sym, RNTI, Power, Slots             | Add the control channel in the first symbols of the chosen downlink slots.                                                                                      |
| PDSCH                    | Enable, DMRS, Start/Num RB, Start/Num Sym, Modulation, Power, Slots | Add the data channel and its DMRS pilots in the chosen downlink slots.                                                                                          |
| Controls                 | Select Output Folder, Generate, Show Grid, Transmit, Exit           | Choose where files go, build the waveform, view the grid, send it over the air, or quit.                                                                        |

As soon as μ or the bandwidth is changed, the read-only boxes (SCS, PRBs, FFT length, Fs) update, so the effect of Equation (37.3) can be seen directly. **Generate NR Waveform** builds the signal, saves the IQ file and shows the time- and frequency-domain plots; **Show Grid** draws the resource grid; **Transmit Over-the-Air** streams the saved file through YESDR Studio. The Transmit button stays disabled until a waveform has been generated.

### Code walkthrough

1.  **Carrier.** A signal builder is created for the chosen numerology and bandwidth, the carrier is configured with the sample rate and FFT size, and an empty resource grid is initialised:

    ```python
    signal = pynr.NRSignalBuilder(bandwidth_mhz=bw, numerology=mu, cell_id=1)
    signal.configure_carrier(sample_rate=fs, fft_size=fft).initialize_grid()
    ```

2.  **SSB.** The synchronisation block is added to the SSB slots, centred in the band, with a power boost:

    ```python
    signal.add_ssb(start_rb=(prbs - 20) // 2, start_symbol=0,
                    slot_pattern=ssb_slots, power=10.0)
    ```

    `(prbs − 20) // 2` centres the 20-RB SSB in the carrier. It is placed in symbols 0–3 of each SSB slot.

3.  **PDCCH.** The control channel is added in the first symbols of the downlink slots. If a slot also carries the SSB, the start symbol is pushed to 4 so that they do not overlap:

    ```python
    signal.add_coreset_pdcch(start_rb=start_rb, num_rb=num_rb,
                              start_symbol=start_sym, num_symbols=num_sym,
                              slot_pattern=pdcch_slots, power=6.0,
                              rnti=int(rnti, 16))
    ```

4.  **PDSCH and DMRS.** The data channel fills the remaining symbols, and the DMRS pilots are inserted at fixed symbol positions within it:

    ```python
    pdsch = signal.add_pdsch(start_rb=start_rb, num_rb=num_rb,
                              start_symbol=start_sym, num_symbols=num_sym,
                              slot_pattern=pdsch_slots,
                              modulation='QPSK', power=10.0)
    pdsch.add_dmrs(start_rb=start_rb, stop_rb=start_rb + num_rb,
                   dmrs_positions=abs_dmrs, subcarrier_pattern='even')
    ```

5.  **OFDM and save.** The filled grid is turned into time samples (one IFFT and cyclic prefix per OFDM symbol), normalised, and written as 32-bit complex floats to both a `.iq` and a `.fc32` file, named by the current date and time:

    ```python
    iq = signal.generate_signal()
    iq = iq / np.max(np.abs(iq))          # normalise to full scale
    iq.astype(np.complex64).tofile('IQoutput/<timestamp>.iq')
    ```

6.  **Plots.** `plot_grid_dl`, `plot_time_domain` and `plot_frequency_domain` draw the resource grid, the time-domain magnitude and the power spectrum.

### Notes on the code

-   **Run it from its own folder.** The program finds the pyPhyNR package through a path set relative to the script, so keep `5GSignalGeneratorGui.py` in the folder that contains the `pyPhyNR` sub-folder. (Earlier copies had an absolute path hard-coded to one computer; the version used here sets the path from the script’s own location, so it runs anywhere.)

-   **Two ways to run.** `5GSignalGeneratorGui.py` is the window; `5GSignalGenerator.py` is a plain script that builds one fixed example without a window, useful for scripting or batch generation.

-   **Some channels are simplified.** The pyPhyNR toolkit notes that PBCH, PDCCH and PSS/SSS are still under development, so the generated SSB and control channels are representative for visualisation and RF testing, not a fully standards-compliant signal that a commercial phone could decode. In particular its PSS and SSS differ from TS 38.211, so no standard receiver finds the cell ([Experiment 38](exp38-5g-nr-cell-search-pss-sss-and-the-physical-cell-id.md) makes them as the standard does). The PDSCH, DMRS and the OFDM waveform are the solid parts.

-   **Over-the-air needs YESDR Studio and a USRP.** The Transmit button runs `NR_IQ_USRP_TX.py`, which streams the latest IQ file through YESDR Studio to a USRP-type SDR. It requires YESDR Studio with UHD installed, and the IQ file name is passed to it automatically.

-   **SSB must not overlap data.** The window checks that the SSB slots do not clash with the PDCCH or PDSCH slots and warns if they do.

## Procedure

1.  Open a terminal in the generator folder and start the program:

    ```bash
    $ python3 5GSignalGeneratorGui.py
    ```

2.  In **NR Carrier Configuration**, set **Numerology** to 1 and **Bandwidth** to 10. Check that the program fills in SCS 30 kHz, 24 PRBs, FFT length 512 and Fs 15.36 MSps (Equation 37.3).

3.  Leave the default **TDD Slot Pattern**. Leave **SSB**, **PDCCH** and **PDSCH** enabled with **DMRS** ticked, and the default slots (SSB in slot 0, PDCCH and PDSCH in slots 1 and 2). Set the PDSCH **Modulation** to QPSK.

4.  Click **Select Output Folder** and choose where the files should be saved.

5.  Click **Generate NR Waveform**. The program builds the signal, saves `<timestamp>.iq` and `<timestamp>.fc32`, and opens the time-domain and frequency-domain plots. A message confirms the files were saved.

6.  Click **Show Grid** to see the resource grid. Identify the SSB, PDCCH, PDSCH and DMRS regions using their colours.

7.  Change one parameter at a time and regenerate, watching the grid and the read-out boxes: set the bandwidth to 20 MHz (PRBs rises to 51, FFT to 1024, Fs to 30.72 MSps); change the numerology to 0 (SCS 15 kHz, more slots become one longer slot); change the PDSCH modulation to 64QAM.

8.  To transmit (only with YESDR Studio and a USRP connected, and only on a frequency you are authorised to use or in a contained setup), click **Transmit Over-the-Air**. Observe the signal on a receiver running GQRX, as in [Experiment 5](exp05-spectrum-monitoring-and-wideband-scanning-50-mhz-6-ghz.md).

## Conclusion

A 5G NR downlink signal was built from the ground up: the numerology and bandwidth set the resource grid and sample rate, the SSB, PDCCH, PDSCH and DMRS were mapped onto the grid, and the grid was turned into an OFDM waveform. The resource grid, spectrum and time-domain plots show how the standard organises a 5G transmission, and the saved IQ file can be transmitted over the air to test a real receiver. The experiment connects the OFDM of [Experiment 23](exp23-ofdm-fundamentals-subcarriers-ifft-and-cyclic-prefix.md), the cell-search signals of [Experiment 33](exp33-lte-cell-detection-with-the-pss.md) and the 5G bands of [Experiment 5](exp05-spectrum-monitoring-and-wideband-scanning-50-mhz-6-ghz.md) into one complete downlink.
