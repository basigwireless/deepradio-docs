# Experiment 20: QPSK Over-the-Air Transmission and Reception using Default Deep Radio<sup>®</sup> Forge Blocks

## Aim

To build a complete QPSK link over the air using the standard blocks supplied with Deep Radio<sup>®</sup> Forge: to transmit a repeating text pattern with the Deep Radio<sup>®</sup> Transmitter, to receive it with the Deep Radio<sup>®</sup> Receiver, to recover the carrier frequency, symbol timing and phase, and to check the received bits against the transmitted ones.

## What you will learn

-   How a QPSK transmitter is built from standard Deep Radio<sup>®</sup> Forge blocks: source, constellation modulator with root-raised-cosine (RRC) pulse shaping, scaling and SDR sink

-   How the symbol rate, bit rate and occupied bandwidth follow from the sample rate, the samples per symbol and the excess bandwidth

-   The stages of a practical QPSK receiver: offset tuning, channel filtering and decimation, automatic gain control, coarse frequency correction, symbol timing recovery with a matched filter, carrier phase recovery and symbol decisions

-   Why the receiver has a 90° phase ambiguity, and how differential coding and Gray mapping remove it

-   How to verify the received bit stream against the known transmitted pattern

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver, each with an antenna for the 865–867 MHz band, placed a few metres apart. **Software:** Deep Radio<sup>®</sup> Forge with the flowgraphs `QPSK_TX.grc` and `qpsk_Rx.grc`. The SDRs are connected to the flowgraphs by the **Deep Radio<sup>®</sup> Sink** (transmitter) and the **Deep Radio<sup>®</sup> Source** (receiver); every other block in both flowgraphs is a standard block supplied with Deep Radio<sup>®</sup> Forge.

## Procedure

### Part A: Start the transmitter

1.  Connect the antennas to the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver, and place them a few metres apart.

2.  Open `QPSK_TX.grc` in Deep Radio<sup>®</sup> Forge. Check that center_freq is 866 MHz and tx_vga is 30 dB.

3.  Run the flowgraph. The **TX baseband** window shows the I and Q parts of the transmitted signal: smooth RRC-shaped waveforms that stay between −1 and +1.

### Part B: Start the receiver and lock on to the signal

1.  Open `qpsk_Rx.grc` in Deep Radio<sup>®</sup> Forge (in a second window) and run it.

2.  In the **RX spectrum** plot, find the QPSK signal: a flat-topped block about 108 kHz wide, 250 kHz to the right of the centre of the plot. The spike at the centre of the plot is the receiver’s DC offset, which the offset tuning keeps away from the signal.

3.  Adjust **rf_gain** so that the signal is well above the noise floor (20–30 dB) but the noise floor does not rise and no extra copies of the signal appear.

4.  Look at the **Constellation (4 dots = locked)** plot. If the points form a spinning ring, the frequency offset is too large for the loops: move **fine_tune** in 100 Hz steps (try both directions, up to a few kilohertz) until the ring collapses into four clusters.

5.  When four steady clusters appear, the receiver has locked frequency, timing and phase. Note their position: they may sit on the diagonals rotated by any multiple of 90°.

### Part C: Check the received bits

1.  In a terminal, go to the folder of the receiver flowgraph and display the end of the output file:

```bash
tail -c 300 rx_qpsk_bits.txt
```

1.  The transmitted pattern “Hi ” is the 24 bits `01001000 01101001 00100000`. When the link works, every 24-bit group in the file is the same: either exactly this pattern, or the same pattern rotated by a fixed number of bits (the receiver does not know where a byte starts).

2.  Save the program below as `check_bits.py` in the same folder and run it with `python3 check_bits.py`. It finds the byte alignment, prints the received text and counts the bit errors against the transmitted pattern.

```python
## Check the bits written by qpsk_Rx.grc against the transmitted pattern "Hi "
bits = open('rx_qpsk_bits.txt').read().replace(' ', '')
bits = bits[-48000:]                       # use the last 48,000 bits

ref = ''.join(f'{b:08b}' for b in b'Hi ')  # 24-bit reference pattern

## Find the offset (0-23) at which the received bits best match the pattern
best_off, best_err, best_n = 0, float('inf'), 0
for off in range(24):
    seg = bits[off:]
    n = len(seg) // 24 * 24
    errors = sum(seg[i] != ref[i % 24] for i in range(n))
    if errors < best_err:
        best_off, best_err, best_n = off, errors, n

seg = bits[best_off:best_off + best_n]
text = bytes(int(seg[i:i + 8], 2) for i in range(0, 240, 8))
print('Alignment offset :', best_off, 'bits')
print('Received text    :', text)
print(f'Bit errors       : {best_err} of {best_n} (BER = {best_err / best_n:.2e})')
```

### Part D: Explore the receiver

1.  Reduce **tx_vga** at the transmitter (stop the flowgraph, change the variable and run again) in steps of 5 dB, or move the antennas apart. At each step, note the spread of the constellation clusters and the BER from `check_bits.py`.

2.  Move **fine_tune** away from its best value. Note how far it can be moved before the constellation starts to spin: this is the pull-in range of the FLL and the Costas loop.

3.  Stop the receiver, set **rx_offset** to 0 and run it again. Observe the DC spike in the middle of the signal and its effect on the constellation.

4.  Stop the transmitter for a few seconds and start it again. Observe that the receiver locks again, possibly with the constellation rotated by a different multiple of 90°, but the received text is still correct.

## Conclusion

A complete QPSK link can be built from the standard Deep Radio<sup>®</sup> Forge blocks. The transmitter needs only a source, the Constellation Modulator and an SDR sink. The receiver must undo the effects of the channel and the hardware in stages: offset tuning avoids the DC spike, the Frequency Xlating FIR Filter selects and decimates the channel, the AGC fixes the level, the FLL Band-Edge corrects the coarse frequency offset, the Polyphase Clock Sync matched-filters the signal and finds the symbol timing, and the Costas loop locks the phase. Differential coding removes the 90° ambiguity of the Costas loop, and Gray mapping keeps most symbol errors to a single bit error.
