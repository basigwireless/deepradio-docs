# Experiment 20: BPSK Text Link over the Air

!!! info "From the book"
    Part VI, Digital Communications. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To send a text file over the air with BPSK using the YESDR Studio flowgraphs `BPSK_TX.grc` and `BPSK_RX.grc`, to watch the text arrive at the receiver while it runs, to change the text while the link is running, and to measure the bit error rate (BER) of the link.

## What you will learn

-   How BPSK carries one bit per symbol, and what its bit rate and bandwidth are.

-   Why the receiver may lock 180° out of phase, and how differential encoding makes the text come out right anyway.

-   How a Costas loop of order 2 locks to a BPSK signal.

-   How the receiver finds frames in a stream of bits with an access code, and how the header and the CRC-32 rebuild and check the text.

-   How to measure the BER of a live link, and how it changes with the transmit power.

-   How BPSK compares with QPSK, uncoded and coded, at the same transmit power.

## The flowgraphs

`BPSK_TX.grc` and `BPSK_RX.grc` follow the signal paths of Figures 19.1 and 19.2 and use the same File Source, Frame Builder, Text Receiver, displays and controls (Tables 19.3 to 19.6). Table 20.2 lists the differences.

**Table 20.2: Differences between the BPSK and QPSK flowgraphs**

| **Item**                             | **QPSK ([Experiment 19](exp19-qpsk-link-synchronisation-and-ber-measurement.md))**                                 | **BPSK (this experiment)**                               |
|:-------------------------------------|:---------------------------------------------------------|:---------------------------------------------------------|
| Constellation object                 | 4 points, Gray map \[0, 1, 3, 2\], rotational symmetry 4 | 2 points, −1 and +1, map \[0, 1\], rotational symmetry 2 |
| Bits per symbol, bit rate            | 2, 160 kbit/s                                            | 1, 80 kbit/s                                             |
| Phase ambiguity, differential coding | 90°, modulus 4                                           | 180°, modulus 2                                          |
| Costas Loop order                    | 4 (Equation 19.12)                                       | 2 (Equation 20.5)                                        |
| After the Differential Decoder       | Map, then Unpack K Bits (k = 2)                          | Bits go straight to the Text Receiver                    |
| Text Receiver decimation             | 1600 bits                                                | 800 bits (both 100 readings per second)                  |
| Frames per second                    | about 233                                                | about 116                                                |
| Constellation display                | 4 dots when locked                                       | 2 dots on the real axis when locked                      |

A frame is 688 bits long (8 + 10 + 64 + 4 bytes), so at 80 kbit/s about 116 frames arrive per second, and the 426-byte `tx_message.txt` (seven frames) is sent about 17 times per second. Leave the **Channel coding** chooser Off at both ends except in Part H.

## Procedure

### Part A: Start the transmitter

1.  Connect the antennas to the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver, and place them a few metres apart. Over the air, use only the licence-exempt 865–867 MHz band at low power, or connect the two radios with a cable and a 30–40 dB attenuator.

2.  Open `BPSK_TX.grc` in YESDR Studio and run it. Check that the **Carrier frequency** slider is at 866 MHz, the **TX VGA gain** slider at 30 dB and **Channel coding** Off.

3.  The **TX baseband** window shows the I part of the signal, a smooth RRC-shaped waveform that moves between about −0.5 and +0.5; the Q part stays at zero.

### Part B: Start the receiver and lock on to the signal

1.  Open `BPSK_RX.grc` in YESDR Studio (in a second window) and run it.

2.  In the **RX spectrum** plot, find the BPSK signal: a flat-topped block about 108 kHz wide, 250 kHz to the right of the DC spike in the centre. Adjust **rf_gain** so that it is 20–30 dB above the noise floor.

3.  Look at the **Constellation (2 dots = locked)** plot. If the points form a spinning ring, move **fine_tune** in 100 Hz steps until they collapse into two dots on the real axis. Note on which side each dot sits.

### Part C: Watch the text arrive

1.  The status line under the controls shows the latest received text, the number of frames, the BER and how much of the file has arrived. The **Bit error rate and frames** display shows the same values; the text file reaches 100 % received within a fraction of a second.

2.  Open a terminal in the folder of the receiver flowgraph and watch the received file. `watch` shows the file again every half second, as the Text Receiver saves it:

```bash
$ watch -n 0.5 cat rx_message.txt
```

1.  Press Ctrl+C to stop `watch`, then compare the received file with the sent one:

```bash
$ cmp rx_message.txt tx_message.txt && echo "identical"
```

### Part D: Change the text while the link runs

1.  Leave the receiver and the `watch` command running. Stop the transmitter, open `tx_message.txt` in a text editor, replace the text with a message of your own (any length; plain ASCII is easiest to read) and save it.

2.  Start the transmitter again. Within a second the receiver locks again, the status line shows your message, and `watch` shows the new file. If the new text has a different length, the receiver starts a new copy at once (the header gives the length); if it has the same length, the receiver notices that frames which pass the CRC no longer agree with the old copy, prints “new text from the transmitter: starting a new copy” and starts again.

3.  Press **Reset BER**. The frames that arrived while the transmitter restarted were partly lost; after the reset the BER is again that of the link alone. If the receiver uses a copy of the old file as ref_file, it stops using it as soon as a correct frame disagrees with it, and measures the BER against the CRC-checked bytes instead.

4.  Send two or three more messages in the same way. Note how long each takes to appear in rx_message.txt.

### Part E: BER against transmit power

1.  Restore the original `tx_message.txt` (or keep your own) and restart both flowgraphs.

2.  With the link running, reduce the **TX VGA gain** slider from 30 dB in steps of 5 dB. At each step press Reset BER, wait at least 20 s (1.6 million bits at 80 kbit/s) and record the BER since the start, the frames with a CRC error and whether the text is still received correctly in Table 19.3. Continue until the receiver loses lock. Part G compares this table with the QPSK link.

3.  When errors begin, look at rx_message.txt and at the constellation. Do wrong letters appear in the file?

**Table 20.3: BPSK bit error rate against transmit gain**

| **tx_vga (dB)** | **BER** | **Frames with CRC error (%)** | **Spread of the dots** | **Text received correctly?** |
|:----------------|:--------|:------------------------------|:-----------------------|:-----------------------------|
| 30              |         |                               |                        |                              |
| 25              |         |                               |                        |                              |
| 20              |         |                               |                        |                              |
| 15              |         |                               |                        |                              |
| 10              |         |                               |                        |                              |
| 5               |         |                               |                        |                              |

### Part F: The 180° ambiguity

1.  Set the TX VGA gain back to 30 dB. Stop and start the transmitter several times and note each time on which side the two dots sit. The receiver locks at 0° or at 180°, but the text stays correct and the BER stays at 0.

2.  Stop both flowgraphs. In `BPSK_TX.grc` set **Differential** of the Constellation Modulator to False, and in `BPSK_RX.grc` disable the **Differential Decoder** and connect the Constellation Decoder straight to the Text Receiver. Run both and restart the transmitter several times. Record each time whether frames are found and whether the text is correct.

3.  Undo the changes of step 2.

### Part G: Compare with QPSK

1.  Copy the BPSK results of Table 20.3 into Table 20.4, next to the QPSK results of Table 19.9 ([Experiment 19](exp19-qpsk-link-synchronisation-and-ber-measurement.md)) at the same tx_vga. If you have not done Part E of [Experiment 19](exp19-qpsk-link-synchronisation-and-ber-measurement.md), run `QPSK_TX.grc` and `qpsk_Rx.grc` now with the same antennas, rf_gain and steps.

2.  Find the tx_vga at which each link reaches a BER of about 10^−3^. By Equation (19.13) BPSK has twice the energy per bit at the same transmit power, so it should reach this BER with about 3 dB less transmit gain. Plotted against *E*~b~/*N*~0~ (Figure 19.3a), the two links should have the same BER.

**Table 20.4: BPSK and QPSK at the same transmit gain**

| **tx_vga (dB)** | **QPSK BER** | **QPSK CRC errors (%)** | **BPSK BER** | **BPSK CRC errors (%)** |
|:----------------|:-------------|:------------------------|:-------------|:------------------------|
|                 |              |                         |              |                         |
|                 |              |                         |              |                         |
|                 |              |                         |              |                         |
|                 |              |                         |              |                         |
|                 |              |                         |              |                         |

### Part H: Coded QPSK or uncoded BPSK?

Coded QPSK and uncoded BPSK use the same bandwidth and send text at almost the same rate (62 and 60 kbit/s, Table 19.8). Compare uncoded BPSK (Table 20.3) with the coded QPSK link of [Experiment 19](exp19-qpsk-link-synchronisation-and-ber-measurement.md), Part G:

1.  From Tables 20.3 and 19.10, find the lowest tx_vga at which each delivers the complete file with fewer than 10 % of frames lost.

2.  Which link would you use for a weak signal, and which when the signal is strong and a high bit rate is wanted?

## Conclusion

BPSK sends one bit per symbol on two opposite carrier phases. The receiver chain of the QPSK link works for BPSK with a Costas loop of order 2, a differential decoder of modulus 2 and no bit unpacking. Differential encoding removes the 180° ambiguity of the Costas loop at the cost of about doubling the BER. The access code, the header and the CRC-32 turn the stream of bits into a text file that is updated while the link runs and contains only checked text. At the same transmit power BPSK is about 3 dB more robust than QPSK, at half the bit rate.
