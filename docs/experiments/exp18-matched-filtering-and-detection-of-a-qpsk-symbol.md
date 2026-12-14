# Experiment 18: Matched Filtering and Detection of a QPSK Symbol

## Aim

To transmit single QPSK symbols from the Deep Radio<sup>®</sup> Transmitter, receive them with the Deep Radio<sup>®</sup> Source, and detect the two bits of each symbol with a matched filter and a pair of pilot symbols that measure both the carrier phase and the residual frequency offset.

## What you will learn

-   How a QPSK symbol carries two bits, and what Gray mapping does

-   Why QPSK needs a more accurate phase reference than BPSK, and why one pilot is not enough

-   How two pilots, one before and one after the data symbol, give the phase at the data instant by interpolation

-   How the same two pilots measure the frequency offset between the two radios, and the limit on that offset

-   How to read the matched-filter output, the constellation and the detected dibits on the receiver

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and a receiving SDR (the Deep Radio<sup>®</sup> Source), with antennas or a cable and a 30–40 dB attenuator. **Software:** Deep Radio<sup>®</sup> Forge with the Deep Radio<sup>®</sup> blocks, and the two flowgraphs `QPSK_MF_TX.grc` and `QPSK_MF_RX.grc`. This experiment continues [Experiment 17](exp17-matched-filtering-and-detection-of-a-bpsk-symbol.md), which should be done first: the pulse shapes, the matched filter and its SNR gain are the same, and only the symbol, the frame and the detector change.

## Procedure

1.  Open both flowgraphs. Set the **Symbol duration T** to 50 µs on both, the **Pulse shape** to Rectangular and the **Receive filter** to Matched to rectangular. Set both centre frequencies to 866 MHz and a low TX gain.

2.  Run the receiver, then the transmitter. Set the **Transmit mode** to Continuous and the **QPSK data symbol** to cycle. Read the **Residual frequency offset** display and add it to the **Frequency offset correction** slider until the residual is within a few hundred hertz of 0. The Detection box should now show a residual offset from the pilots close to 0 as well.

3.  Return to **Single symbol on each SEND click** and select the data symbol 11. Press **SEND**. The time sink shows a pilot, a data pulse and a second pilot 2*T* apart, and the constellation point appears in the upper right quadrant. The Detection box should report the last symbol as 11.

4.  Repeat for 01, 10 and 00. The constellation point should move to the upper left, lower right and lower left quadrants, and the detected symbol should match each time.

5.  Select the **cycle** setting and press SEND once. Four frames go out 2 ms apart; check that the last eight symbols in the Detection box read 00 01 11 10, repeated as you press SEND again.

6.  Move the **Phase rotation** slider. The raw I and Q traces change, but the corrected constellation points and the detected symbols do not.

7.  Offset the **Frequency offset correction** slider from its best value by 500 Hz, 1000 Hz, 2000 Hz and 3000 Hz. Note the residual offset reported from the pilots, and the offset at which the detected dibits become wrong. Compare it with Equation (18.9) in the book.

8.  Change the pulse to RRC and raise the **Added noise amplitude** until the constellation points spread into clouds. Note the noise level at which points begin to cross into the wrong quadrant and dibits are wrongly detected. Repeat with the receive filter set to No filter.

## Conclusion

QPSK doubles the bit rate of BPSK in the same bandwidth by using both the I and the Q axes, with Gray mapping so that a likely error costs one bit. Its smaller phase margin, ±45° against ±90°, means the carrier phase must be known more accurately. Two pilots, one on each side of the data symbol, give that phase by interpolation, remove the drift caused by a frequency offset, and measure the offset itself, within the range of ±1/(8*T*).
