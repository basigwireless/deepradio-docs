# Experiment 23: OFDM Fundamentals: Subcarriers, IFFT and Cyclic Prefix

!!! info "From the book"
    Part VII, Multicarrier Communications: OFDM and OTFS. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To generate an OFDM signal on a chosen set of subcarriers with a flowgraph built only from default YESDR Studio blocks (OFDM Carrier Allocator, inverse FFT and Cyclic Prefixer), to transmit it over the air with the Deep Radio<sup>®</sup> Transmitter, and at the receiver to identify and measure the active subcarriers on the spectrum and waterfall displays and to observe the cyclic prefix of every OFDM symbol. The sample rate and the FFT size, and so the subcarrier spacing, can be changed.

## What you will learn

-   How an OFDM symbol is built with the IFFT and a cyclic prefix, and how each step maps to a standard block

-   How the sample rate and FFT size set the subcarrier spacing and the symbol duration, and how to change both

-   How a subcarrier index maps to an IFFT bin and to a radio frequency

-   What the spectrum of an OFDM subcarrier looks like, and why the modulation does not change it

-   How the OFDM blocks use tagged streams to know where each OFDM symbol starts

-   How to measure the subcarriers on a spectrum display, and how a receiver finds the cyclic prefix by correlating the signal with itself

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and Receiver, with antennas or a cable and a 30–40 dB attenuator. **Software:** YESDR Studio, with the flowgraphs `OFDM_STD_TX.grc` (transmitter) and `OFDM_STD_RX.grc` (spectrum and cyclic-prefix receiver). No Embedded Python blocks are used.

## The flowgraphs

### Transmitter: OFDM_STD_TX

Figure 23.3 shows the transmitter chain, and the table describes each block.

![Transmitter flowgraph OFDM_STD_TX (block chain)](images/exp23-fig1.webp)

*Figure 23.3: Transmitter flowgraph OFDM_STD_TX (block chain)*

| **Block**                | **Role**                                                                                                                                                                                                                 |
|:-------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Random Uniform Source    | Random values 0–63, the data.                                                                                                                                                                                            |
| Chunks to Symbols        | Maps each value to a constellation point. Its table repeats the 2, 4, 16 or 64 points of the chosen modulation to 64 entries, so the source can stay at 0–63 and the **Modulation** menu works while the flowgraph runs. |
| Stream to Tagged Stream  | Groups `len(subcarriers)` symbols into one OFDM symbol.                                                                                                                                                                  |
| OFDM Carrier Allocator   | Places the symbols on the subcarriers. No pilots or sync words are used.                                                                                                                                                 |
| FFT (Reverse, Shift)     | The inverse FFT of Equation (23.1).                                                                                                                                                                                      |
| OFDM Cyclic Prefixer     | Copies the last *N*~cp~ samples to the front of each symbol (Equation 23.5).                                                                                                                                             |
| Multiply Const, Tag Gate | Scales the peaks below 1 and removes the length tags.                                                                                                                                                                    |
| Deep Radio<sup>®</sup> Transmitter   | Soapy HackRF Sink at 866 MHz and 2 MS/s, with the TX VGA gain slider.                                                                                                                                                    |
| QT GUI sinks             | The symbols on the subcarriers (constellation), the transmitted spectrum and the I and Q signals.                                                                                                                        |

The **Sample rate** menu changes the sample rate of the transmitter and the displays while the flowgraph runs, so the subcarrier spacing changes immediately and the subcarriers move on the spectrum. A label below the controls shows the current subcarrier spacing, *T*~u~, *T*~cp~, *T*~s~ and *N*. The **CP length** menu (4, 8, 16 or 32 samples) also works while the flowgraph runs. The OFDM Cyclic Prefixer has no setting that can be changed while running, so a **Python Snippet** block (`live_cp`) replaces it with a new one of the chosen length, without stopping the flowgraph; the receiver sees a short disturbance of one or two symbols at the moment of the change. The variables `fft_len` and `subcarriers` (default `[-24, -5, 6, 20]`) are used to build the carrier allocator and the FFT, which cannot change them while running, so edit the variable and run the flowgraph again. Use subcarriers between −*N*/2 and +*N*/2 and never 0, which is the carrier frequency, where the transmitter’s LO leakage and the receiver’s DC spike sit.

### Receiver: OFDM_STD_RX

The receiver does not demodulate the signal. It shows the spectrum and the cyclic prefix. The **Deep Radio<sup>®</sup> Receiver** (Soapy RTL-SDR Source) is tuned to 866 MHz, with an **RX sample rate** menu of 2.048, 2.56 or 3.2 MS/s (RTL-SDR rates; default 2.56 MS/s, so the whole 1.5 MHz band of the default signal fits in the display). Set the **TX sample rate** menu to the transmitter’s rate: the label then shows the expected subcarrier spacing and the frequency of each subcarrier *k*. A signal wider than the RX sample rate, for example any subcarrier more than 1.6 MHz from the carrier, is outside the display. A **QT GUI Frequency Sink** with a 16,384-point FFT gives a resolution of 2.56 MHz/16,384 ≈ 156 Hz, 200 times finer than the subcarrier spacing, and a **QT GUI Waterfall Sink** shows the subcarriers as vertical lines over time. The **Frequency correction (ppm)** slider removes the crystal error of the receiver: an error of 25 ppm is 21.7 kHz at 866 MHz, close to one subcarrier spacing, so correct it before measuring.

**Cyclic prefix display.** A **Rational Resampler** converts the receiver samples to the transmitter’s sample rate, so that a delay of `fft_len` samples is exactly one useful symbol, and an **AGC** normalises the level. A **Delay** (*N*), **Multiply Conjugate** and **Moving Average** (*N*~cp~) compute *c*\[*n*\] of Equation (23.14), **Complex to Mag**, a second Moving Average of \|*r*\|^2^ and **Divide** give ρ\[*n*\] of Equation (23.15), and **Complex to Mag**, **Subtract** and **Abs** give the magnitude difference. A **QT GUI Time Sink** shows both, triggered when ρ rises through 0.8, so that the display is aligned to the symbols. Set `fft_len` in the receiver and its **CP length** menu to the transmitter’s values. The CP length menu changes the two moving averages while the receiver runs, so it can follow the transmitter live; after changing a sample-rate menu, run the receiver again so that the resampler is rebuilt for the new ratio.

**Transmitting legally.** As in [Experiment 8](exp08-occupied-bandwidth-of-a-transmitted-signal.md), use the 865–867 MHz band at low power, or a cable with a 30–40 dB attenuator. At sample rates above 2 MS/s the subcarriers can fall outside this band, so use the cable for those settings.

## Procedure

### Part A: Transmit and identify the subcarriers

1.  Open both flowgraphs. Check that the transmitter uses 866 MHz and 2 MS/s, and the receiver 866 MHz and 2.56 MS/s. Set the TX VGA gain to about 20 dB (lower with a cable).

2.  Run the receiver, then the transmitter. Four peaks should appear in the received spectrum. If they are all shifted by the same amount, adjust the frequency correction until the peaks sit at the frequencies of the table.

3.  Read the frequency of each peak with the mouse and record it next to the predicted value. Note the single line at 866 MHz, which is the DC spike of the receiver and sits on the unused subcarrier 0.

### Part B: Subcarrier spacing and lobe width

1.  Zoom in on one subcarrier and measure the width of its main lobe between the first nulls. Compare with 2/*T*~s~ = 50 kHz.

2.  Stop the transmitter, set `subcarriers` to `list(range(-26, 0)) + list(range(1, 27))` and run it again. Measure the width of the flat block and compare with 52 × 31.25 kHz = 1.625 MHz. Note the small dip at the empty DC subcarrier.

3.  Set `subcarriers` to two neighbours, for example `[3, 4]`, and confirm that their peaks are 31.25 kHz apart.

### Part C: Changing the sample rate and the subcarrier spacing

1.  With the default subcarriers, change the transmitter’s **Sample rate** from 2 to 4 MS/s while it runs, and set the receiver’s **TX sample rate** to match. Measure the new subcarrier frequencies and the spacing, and compare with the label and the spacing table. Which subcarriers are now outside the 865–867 MHz band?

2.  Return to 2 MS/s. Stop the transmitter, set `fft_len` to 128 and run it again. Measure the frequencies of the same four subcarriers and explain why they moved closer to the carrier.

3.  Find two settings that give a spacing of 31.25 kHz (from the table), use the subcarriers `[3, 4]` with each, and confirm that the measured spacing is the same.

### Part D: Modulation and cyclic prefix

1.  While transmitting, change the **Modulation** menu from BPSK to 64QAM. Watch the constellation display at the transmitter change, and confirm that the received spectrum does not.

2.  While the flowgraph runs, choose 4, 8, 16 and 32 in turn in the **CP length** menu and watch the label and the spectrum. Measure the main-lobe width each time and explain the change with *T*~s~ = (*N* + *N*~cp~)/*f*~s~.

### Part E: Observing the cyclic prefix

1.  Set the transmitter to all 52 subcarriers (as in Part B), QPSK, 2 MS/s, *N* = 64 and *N*~cp~ = 16, and run the receiver with the same `fft_len`, `cp_len` and TX sample rate. With many subcarriers the signal between the CPs looks like noise, which makes the CP stand out best.

2.  On the cyclic prefix display, measure the time between two peaks of ρ and compare with *T*~s~ = 40 µs. Measure the width of the rising edge of a peak and compare with *T*~cp~ = 8 µs.

3.  Find the stretches where the magnitude difference is close to zero. Measure their length and their position relative to the peaks of ρ.

4.  While both flowgraphs run, choose 32 in the transmitter’s **CP length** menu and watch the display, then choose 32 in the receiver’s menu as well. Measure the new peak spacing and edge width, and compare with Equation (23.5).

5.  Choose a receiver CP length different from the transmitter’s, for example 8 while the transmitter uses 16. What happens to the height and shape of the peaks? Then set the receiver’s `fft_len` wrong (for example 128). Why do the peaks disappear?

6.  Return to 4 subcarriers. Why is the difference between the CP and the rest of the symbol less clear with few subcarriers?

## Conclusion

An OFDM signal with chosen subcarriers was generated with the default Random Source, Chunks to Symbols, OFDM Carrier Allocator, FFT and Cyclic Prefixer blocks, transmitted with the Deep Radio<sup>®</sup> Transmitter and analysed with a spectrum and waterfall display in YESDR Studio. The measured subcarrier frequencies, spacing and lobe widths followed Δ*f* = *f*~s~/*N* and *T*~s~ = (*N* + *N*~cp~)/*f*~s~, and changing the sample rate or the FFT size moved the subcarriers as predicted. At the receiver, the cyclic prefix of every symbol was found by correlating the signal with itself one useful symbol earlier.
