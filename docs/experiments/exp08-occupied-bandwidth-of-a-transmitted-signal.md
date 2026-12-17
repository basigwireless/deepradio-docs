# Experiment 8: Occupied Bandwidth of a Transmitted Signal

!!! info "From the book"
    Part III, Signal Fundamentals. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To generate band-limited Gaussian noise of adjustable bandwidth with the Deep Radio<sup>®</sup> Transmitter, send it in the licence-exempt band, and observe on the receiver how the occupied bandwidth of the transmitted signal follows the signal-bandwidth control.

## What you will learn

-   What the occupied bandwidth of a signal is, and how a band-limiting filter sets it

-   Why band-limited noise is a convenient signal for measuring bandwidth

-   How the cutoff of the transmit low-pass filter maps to the occupied bandwidth

-   How the sample rate limits the bandwidth that can be transmitted and received

-   How to measure the occupied bandwidth from a spectrum, and the effect of the filter roll-off

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver (the Deep Radio<sup>®</sup> Source), with antennas or a cable and attenuator. **Software:** YESDR Studio with the Deep Radio<sup>®</sup> blocks.

## The flowgraphs

### Transmitter

Figure 8.2 is the transmitter flowgraph. A **Noise Source** (Gaussian) feeds a **Low Pass Filter** whose cutoff is half the Signal bandwidth control. A **Multiply Const** scales the level, and the signal goes to the **Deep Radio<sup>®</sup> Sink** (which drives the transmitter’s SDR) and to a frequency sink showing the transmitted spectrum.

![Transmitter flowgraph for band-limited noise](images/exp08-fig1.webp)

*Figure 8.2: Transmitter flowgraph for band-limited noise*

### Receiver

Figure 8.3 is the receiver flowgraph. The **Deep Radio<sup>®</sup> Source** delivers IQ samples to a frequency sink (the received spectrum) and a waterfall sink, both tuned to the transmit frequency.

![Receiver flowgraph](images/exp08-fig2.webp)

*Figure 8.3: Receiver flowgraph*

**Controls of the two flowgraphs**

| **Control**           | **Range / value**          | **Meaning**                                                                   |
|:----------------------|:---------------------------|:------------------------------------------------------------------------------|
| Signal bandwidth (TX) | 50 kHz – 2 MHz             | Sets the low-pass cutoff to half this value, so it is the occupied bandwidth. |
| Centre frequency      | 70 MHz – 1.7 GHz (866 MHz) | Carrier frequency of both the transmitter and the receiver.                   |
| TX VGA gain           | 0 – 47 dB                  | Transmit gain. It changes the level, not the bandwidth.                       |
| RX gain               | 0 – 40 dB                  | Receive gain; set it so the band is clear but not overloaded.                 |
| TX sample rate        | 4 MS/s                     | Transmit sample rate; must exceed the bandwidth.                              |
| RX sample rate        | 2.048 MS/s                 | Receive window ±1.024 MHz; raise it for bands wider than about 2 MHz.         |

**Transmitting legally.** The example uses 866 MHz because the 865–867 MHz band is licence-exempt in India for low-power short-range devices, unlike the cellular bands of [Experiment 5](exp05-spectrum-monitoring-and-wideband-scanning-50-mhz-6-ghz.md). Keep the transmit gain low and within the current power limit, or connect the transmitter to the receiver by a cable with a 30–40 dB attenuator instead of radiating over the air.

### How the receiver works, step by step

The receiver flowgraph (Figure 8.3) has no demodulator: its only job is to show the spectrum of the transmitted band accurately enough to measure its occupied bandwidth.

**Step 1 – Capture (Deep Radio<sup>®</sup> Source).** The source is tuned to the centre frequency (866 MHz) with the gain of the RX gain slider. It delivers complex samples whose spectrum covers ±*f*~s~/2 around the centre.

**Step 2 – Spectrum (QT GUI Frequency Sink).** The sink takes FFTs of 4096 samples and plots their power. Its resolution bandwidth is

$$\mathrm{RBW} = \frac{f_{s}}{N_{\mathrm{FFT}}} = \frac{2.048\times 10^{6}}{4096} = 500~\mathrm{Hz}\tag{8.3}$$ which is far finer than the smallest bandwidth of the transmitter (50 kHz), so the edges of the noise band are resolved clearly. Averaging in the sink’s control panel smooths the noise-like spectrum, which makes the flat top and the edges easier to read.

**Step 3 – History (QT GUI Waterfall Sink).** The waterfall uses the same FFT size and shows the spectrum over time, so a change of the Signal bandwidth slider appears as a step in the width of the band.

**Step 4 – Measuring the bandwidth.** Read the frequencies at which the spectrum has fallen by the chosen amount (for example 3 dB or 20 dB) below the flat top on each side; their difference is the occupied bandwidth at that level.

**Check the sample rate.** In the saved flowgraph, the variable samp_rate is 2.048 MS/s and both sinks use it for their frequency axis, but the Deep Radio<sup>®</sup> Source itself is set to 2.4 MS/s. The sinks then label a 2.4 MHz band as 2.048 MHz, so every measured frequency offset and bandwidth reads too small by the factor

$$\frac{2.048}{2.4} = 0.853\tag{8.4}$$ For example, a 1 MHz wide band is displayed as 853 kHz. Set the Sample Rate of the Deep Radio<sup>®</sup> Source to `samp_rate` so that the source and the sinks agree.

## Procedure

1.  Set both the transmitter and the receiver **Centre frequency** to 866 MHz. On the transmitter, set the **Signal bandwidth** to 200 kHz and a low **TX VGA gain**. On the receiver, set a **RX gain** that shows the band clearly.

2.  Run the transmitter flowgraph, then the receiver flowgraph. A flat block of noise about 200 kHz wide should appear in the received spectrum, centred on the carrier, with a continuous band in the waterfall.

3.  Change the **Signal bandwidth** slider in steps from 50 kHz up to 2 MHz. Watch the block in the received spectrum widen and narrow to match the slider.

4.  Measure the occupied bandwidth. Read the width of the flat block a few dB below its top, and compare it with the slider value. They should agree, apart from the filter’s roll-off at the edges.

5.  Look at the edges: they are not vertical but slope over the transition band of the filter. Note the DC spike at the exact centre, which stays put as you change the bandwidth.

6.  Change the **TX VGA gain**. The block moves up and down in level but keeps the same width, showing that gain sets power, not bandwidth.

7.  Set the **Signal bandwidth** to 2 MHz. The band now fills most of the ±1.024 MHz receiver window and its edges reach the sides. Raise the receiver **sample rate** (for example to 4 MS/s) to see the whole band with room to spare.

## Conclusion

Band-limited Gaussian noise is a simple, direct way to show and measure occupied bandwidth. The transmit low-pass filter sets the bandwidth: with its cutoff at half the Signal bandwidth control, the occupied bandwidth equals the control, as seen on the receiver. The sample rate sets the largest bandwidth that can be sent and shown, and the filter’s transition band softens the edges of the measured spectrum.
