# Experiment 16: Transmit Bandwidth and Occupied Spectrum

## Aim

To generate band-limited Gaussian noise of adjustable bandwidth with the Deep Radio<sup>®</sup> Transmitter, send it in the licence-exempt band, and observe on the receiver how the occupied bandwidth of the transmitted signal follows the signal-bandwidth control.

## What you will learn

-   What the occupied bandwidth of a signal is, and how a band-limiting filter sets it

-   Why band-limited noise is a convenient signal for measuring bandwidth

-   How the cutoff of the transmit low-pass filter maps to the occupied bandwidth

-   How the sample rate limits the bandwidth that can be transmitted and received

-   How to measure the occupied bandwidth from a spectrum, and the effect of the filter roll-off

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and a receiving SDR (the Deep Radio<sup>®</sup> Source), with antennas or a cable and attenuator. **Software:** Deep Radio<sup>®</sup> Forge with the Deep Radio<sup>®</sup> blocks.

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
