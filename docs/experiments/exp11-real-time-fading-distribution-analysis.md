# Experiment 11: Real-Time Fading Distribution Analysis

## Aim

To capture a signal with the Deep Radio<sup>®</sup> Source in Deep Radio<sup>®</sup> Forge and classify its small-scale fading in real time as Rayleigh or Rician, estimating the Rician K-factor and the Nakagami-m parameter from the amplitude distribution, and relating it to the channel autocorrelation and coherence time.

## What you will learn

-   The difference between Rayleigh (no line of sight) and Rician (line of sight present) fading

-   The Rician K-factor and the Nakagami-m parameter, and how they describe a channel

-   How the channel autocorrelation and coherence time describe how fast it changes (the Doppler effect)

-   How a histogram of the received amplitude is fitted to the two models and the better one chosen

-   How to read the real-time fading verdict produced by the analyzer block

-   How to create line-of-sight and non-line-of-sight conditions and watch the classification change

**Hardware:** the Deep Radio<sup>®</sup> Transmitter (to send a test tone) and a receiving SDR (the Deep Radio<sup>®</sup> Source), each with an antenna. **Software:** Deep Radio<sup>®</sup> Forge with the Deep Radio<sup>®</sup> blocks and the Fading Distribution Analyzer block.

## Procedure

1.  **(Optional) Start the transmitter.** On the Deep Radio<sup>®</sup> Transmitter, open and run the transmitter flowgraph (Figure 11.3 in the book). Set the Signal Source to a cosine, choose the carrier frequency (for example 810 MHz) and a modest gain. This sends a steady tone. Keep transmit power low and, for a self-contained test, connect the two units by cable with an attenuator rather than over the air.

2.  **Start the analyzer.** On the receiver, open and run the analysis flowgraph (Figure 11.4 in the book). Tune the Deep Radio<sup>®</sup> Source to the same frequency, set the sample rate (2.4 MS/s) and the channel bandwidth of the low-pass filter (100 kHz), and a gain that does not overload the receiver.

3.  **Read the verdict.** Watch the “Fading verdict” box and the console. With a strong steady signal and a clear path, the analyzer should report RICIAN with a positive K-factor; with only scattered signals, it should report RAYLEIGH.

4.  **Create a line of sight.** Point the receiving antenna straight at the transmitter with nothing in between. The K-factor should rise and the verdict move towards RICIAN.

5.  **Remove the line of sight.** Block the direct path (stand between the antennas, or point the antenna away so it receives mainly reflections). The K-factor should fall towards −∞ dB and the verdict move to RAYLEIGH.

6.  **Add movement.** Move the antenna slowly, or wave a metal sheet nearby, to vary the multipath. Watch the K-factor and Nakagami m change as the channel changes.

7.  **Try a real signal.** Stop the transmitter and tune the receiver to a GSM channel ([Experiment 26](exp26-decoding-gsm-control-signals.md)) or an FM station ([Experiment 13](exp13-decoding-commercial-fm-signals-psd-and-decimation.md)). Classify the fading of a real broadcast signal.

## Conclusion

The Fading Distribution Analyzer classifies a channel’s small-scale fading live, from the shape of the received amplitude histogram. By fitting both the Rayleigh and Rician models and comparing them with the Akaike Information Criterion, it reports the Rician K-factor, the Nakagami-m parameter and a Rayleigh-or-Rician verdict. Creating and removing a line-of-sight path makes the verdict and the K-factor change as expected, turning the statistical fading theory of [Experiment 10](exp10-verification-of-the-rayleigh-fading-channel-model.md) into a hands-on, real-time measurement.
