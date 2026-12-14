# Experiment 21: BPSK Transmission and Reception (Live Text)

## Aim

To transmit text messages live over a BPSK link and decode them at the receiver. Two methods are given: Method 1 uses Python scripts, and Method 2 uses Deep Radio<sup>®</sup> Forge flowgraphs.

## Method 1: Using Python Scripts

### Part A: BPSK Live Text Transmission

1.  Open **Files** and go to the `BPSK_Latest` folder.

2.  Open a terminal in this folder.

3.  Run `python3 BPSK_TX_Live.py`.

<figure markdown>
![Starting the BPSK transmitter](images/exp21-fig1.webp)
<figcaption>Figure 21.1: Starting the BPSK transmitter</figcaption>
</figure>

4.  A text box appears for entering data.

5.  Type the message to send and press **Enter**.

### Part B: BPSK Live Text Reception

1.  Open **Files** and go to the `BPSK_Latest` folder.

2.  Open a terminal in this folder.

3.  Run `python3 BPSK_message_decoder.py`.

<figure markdown>
![Starting the BPSK message decoder](images/exp21-fig2.webp)
<figcaption>Figure 21.2: Starting the BPSK message decoder</figcaption>
</figure>

4.  Open a new terminal in the same window.

5.  Run `sudo tail -f decoded_message.txt` to display decoded messages as they arrive.

<figure markdown>
![Following the decoded message file](images/exp21-fig3.webp)
<figcaption>Figure 21.3: Following the decoded message file</figcaption>
</figure>

## Method 2: Using Deep Radio<sup>®</sup> Forge

In this method the BPSK transmitter and receiver are Deep Radio<sup>®</sup> Forge flowgraphs, `BPSK_TX.grc` (Deep Radio<sup>®</sup> transmitter) and `BPSK-DecodeASCIIMessage.grc` (receiver). Both are tuned to 700 MHz.

### Part A: BPSK transmission

1.  Open `BPSK_TX.grc` with Deep Radio<sup>®</sup> Forge (Figure 21.4).

2.  Check that **center_freq** is 700 MHz and that the Deep Radio<sup>®</sup> Sink uses it.

3.  Run the flowgraph. Use the **TX GAIN** slider (10 to 64 dB) to set the transmit power, and the **selector** check box to switch transmission on (ticked) and off (unticked).

4.  The QT GUI Time Sink shows the transmitted ±1 symbols.

<figure markdown>
![BPSK transmitter flowgraph (BPSK_TX.grc)](images/exp21-fig4.webp)
<figcaption>Figure 21.4: BPSK transmitter flowgraph (BPSK_TX.grc)</figcaption>
</figure>

**BPSK transmitter blocks**

| **Block**                  | **Settings**                   | **What it does**                                                  |
|:---------------------------|:-------------------------------|:------------------------------------------------------------------|
| Text to Bits (Byte Output) | —                              | Converts the message text into a stream of bits, one bit per byte |
| Differential Encoder       | Modulus 2, differential coding | Applies Equation 21.1                                             |
| Chunks to Symbols          | Symbol table −1, 1             | Maps bit 0 to −1 and bit 1 to +1                                  |
| Selector                   | Output index = selector        | Sends the symbols to the transmitter (1) or to a Null Sink (0)    |
| Repeat                     | Interpolation 1000 (sps)       | Holds each symbol for 1000 samples (rectangular pulses)           |
| Deep Radio<sup>®</sup> Sink            | 8 MS/s, 700 MHz, RF gain 40 dB | Transmits the signal                                              |
| QT GUI Time Sink           | 8192 points                    | Displays the symbols                                              |

### Part B: BPSK reception and decoding

1.  Open `BPSK-DecodeASCIIMessage.grc` with Deep Radio<sup>®</sup> Forge (Figure 21.5) and run it.

2.  Adjust the **rf_gain_slider**, **if_gain_slider** and **bb_gain_slider** (0 to 100) until the QT GUI Time Sink shows clean symbols at about +1 and −1.

3.  Tick the **selector** check box to pass the recovered symbols to the BPSK Decoder (when it is unticked, they go to a Null Sink).

4.  Adjust the **threshold** (−1 to 1) and **Bit Length** sliders if the message is not decoded. The decoded text is printed in the terminal.

<figure markdown>
![BPSK receiver and decoder flowgraph (BPSK-DecodeASCIIMessage.grc)](images/exp21-fig5.webp)
<figcaption>Figure 21.5: BPSK receiver and decoder flowgraph (BPSK-DecodeASCIIMessage.grc)</figcaption>
</figure>

**BPSK receiver blocks**

| **Block**            | **Settings**                                          | **What it does**                                                  |
|:---------------------|:------------------------------------------------------|:------------------------------------------------------------------|
| osmocom Source       | 1 MS/s, 700 MHz, manual gain (sliders)                | Receives the signal                                               |
| Low Pass Filter      | Decimation 1, cut-off 500 kHz, transition 300 kHz     | Band-limits the received signal                                   |
| Costas Loop          | Order 2, loop bandwidth 0.02                          | Removes the carrier frequency and phase offset for BPSK           |
| Polyphase Clock Sync | 15 samples/symbol, RRC taps, 64 filters, output 1 sps | Finds the best sampling instant and outputs one sample per symbol |
| Selector             | Output index = selector                               | Sends the symbols to the decoder (1) or a Null Sink (0)           |
| BPSK Decoder         | See below                                             | Finds the starting sequence and converts the bits to ASCII text   |
| QT GUI Time Sink     | 202,400 points                                        | Displays the recovered symbols                                    |

The **BPSK Decoder** is a custom block. Its settings are: transmitted bit length 126, transition threshold 0.5, bit validation threshold 0.70, silence threshold 20,000, bit length 670 (controlled by the Bit Length slider), buffer size 1,000,000 and a starting sequence ending in 1, 1, 1. Judging from their names, the thresholds decide when a change between bits is detected, when a bit is accepted and when a message has ended, and the starting sequence marks where each message begins.

## Description

This experiment demonstrates live text communication using Binary Phase Shift Keying (BPSK). Typed text is modulated and transmitted by the SDR; the receiver demodulates it and writes the decoded text to `decoded_message.txt`, which is followed live in a second terminal.
