# Experiment 24: OFDM Text Transmission and Reception

## Aim

To type a text message, send it as one OFDM frame from the Deep Radio<sup>®</sup> Transmitter, and receive and decode it with the Deep Radio<sup>®</sup> Source: finding the frame, removing the frequency offset, measuring and equalising the channel on every subcarrier, and turning the QPSK decisions back into text.

## What you will learn

-   How an OFDM frame is built: subcarriers, pilots, cyclic prefix and a preamble

-   How a text message becomes bits, QPSK symbols on 44 subcarriers, and then a time signal

-   Why the bits are scrambled before transmission

-   How a receiver finds a frame in noise, estimates the frequency offset from two identical preamble copies, and measures the channel H(k)

-   How equalisation with the preamble and phase correction with the pilots give a clean QPSK constellation

-   How to read the receiver displays: the equalised constellation, \|H(k)\|, the received frame and the decoded text

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and a receiving SDR (the Deep Radio<sup>®</sup> Source), with antennas or a cable and a 30–40 dB attenuator. **Software:** Deep Radio<sup>®</sup> Forge with the Deep Radio<sup>®</sup> blocks, and the two flowgraphs `OFDM_TX.grc` and `OFDM_RX.grc`. [Experiment 23](exp23-ofdm-transmission-and-spectrum-analysis.md) introduced OFDM and its spectrum, and [Experiment 18](exp18-matched-filtering-and-detection-of-a-qpsk-symbol.md) detected QPSK symbols with pilots; this experiment puts the two together into a complete message link.

## Procedure

1.  Open both flowgraphs. Set both **Centre frequencies** to 866 MHz, the **TX VGA gain** to a low value (about 20 dB), and connect the radios by a cable with a 30–40 dB attenuator, or place the antennas a metre apart.

2.  Run the receiver, then the transmitter. Set the **Transmit mode** to Continuous. The spectrum of the transmitter should be a flat-topped block about 1.5 MHz wide with a small gap at the centre (the empty DC subcarrier).

3.  On the receiver, watch the \|*r*(*t*)\| display and the Received box. Adjust the **Coarse frequency correction** until frames are decoded and the printed offset is a few kilohertz or less. Adjust the **RX gain** so that the **peak/noise** number is well above the threshold, without overloading the receiver.

4.  Look at the constellation: the 176 points should collect around the four QPSK points, and the \|*H*(*k*)\| plot should show the channel, nearly flat for a cable and rippled in a room.

5.  Return to **Single frame on each SEND click**. Type a new message in the transmitter box, press Enter, then press **SEND**. The Received box should show the message. Try a one-character message, a 43-character message and a 50-character message, and note what the receiver does with the last.

6.  Look at the last transmitted frame on the transmitter time sink: the preamble is 72 µs long and the four data symbols follow, 160 µs in all. Compare the peak-to-average ratio with Figure 24.2 in the book.

7.  Raise the **Added noise amplitude** in steps. Note the SNR that is printed, and the noise level at which the message first contains wrong characters (a bad frame line may appear), and at which frames are no longer found. Lower the **Detection threshold** and see whether weaker frames are found.

8.  Move the antennas, or walk around, while sending in Continuous mode, and watch \|*H*(*k*)\| change. Note how the ripple in \|*H*(*k*)\| relates to the number of paths.

9.  Move the **Coarse frequency correction** away from its best value in 5 kHz steps, up to ±20 kHz. Note the offset that the receiver reports, and the point where it stops decoding correctly; compare it with Equation (24.5) in the book.

## Conclusion

OFDM turns a wideband channel into 48 narrow ones, each seen by the receiver as one complex gain, so a single division per subcarrier removes the channel, however much multipath there is, provided the echoes stay inside the cyclic prefix. A preamble of two identical symbols gives the frame position, the frequency offset (within ±15.6 kHz) and the channel; four pilots remove the phase drift; and a scrambler keeps the peak-to-average power down. Together they carry a 43-character text message in a 232 µs frame.
