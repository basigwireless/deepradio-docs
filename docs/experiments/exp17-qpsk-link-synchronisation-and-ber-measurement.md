# Experiment 17: QPSK Link: Synchronisation and BER Measurement

!!! info "From the book"
    Part VI, Digital Communications. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To build a complete QPSK link over the air using the standard blocks supplied with YESDR Studio: to transmit a text file with the Deep Radio<sup>®</sup> Transmitter, to receive it with the Deep Radio<sup>®</sup> Receiver, to recover the carrier frequency, symbol timing and phase, to save the received text as a file and to measure the bit error rate (BER). The link is then used to measure the BER and the frame error rate as the transmit power is reduced, to compare them with the theory, and to measure how much a convolutional code with Viterbi decoding improves the link.

## What you will learn

-   How a QPSK transmitter is built from standard YESDR Studio blocks: source, constellation modulator with root-raised-cosine (RRC) pulse shaping, scaling and SDR sink

-   How the symbol rate, bit rate and occupied bandwidth follow from the sample rate, the samples per symbol and the excess bandwidth

-   The stages of a practical QPSK receiver: offset tuning, channel filtering and decimation, automatic gain control, coarse frequency correction, symbol timing recovery with a matched filter, carrier phase recovery and symbol decisions

-   Why the receiver has a 90° phase ambiguity, and how differential coding and Gray mapping remove it

-   How frames with an access code let the receiver find where each byte starts, rebuild the text file and measure the bit error rate live

-   What *E*~b~/*N*~0~ is, how the BER of QPSK depends on it, and why the frame error rate matters more than the BER for sending a file

-   How a rate-1/2 convolutional code, an interleaver and a Viterbi decoder correct errors, and how to measure their coding gain on a live link

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver, each with an antenna for the 865–867 MHz band, placed a few metres apart. **Software:** YESDR Studio with the flowgraphs `QPSK_TX.grc` and `qpsk_Rx.grc`. The SDRs are connected to the flowgraphs by the **Deep Radio<sup>®</sup> Sink** (transmitter) and the **Deep Radio<sup>®</sup> Source** (receiver); every other block in both flowgraphs is a standard block supplied with YESDR Studio, except two small Embedded Python blocks, the **Frame Builder** and the **Text Receiver and BER**, that add and read a simple frame structure. The text to send is the file `tx_message.txt`, in the same folder as the flowgraphs.

## The transmitter flowgraph

Figure 17.1 shows the signal path of `QPSK_TX.grc`. A QT GUI Time Sink also displays the transmitted baseband signal.

![Signal path of the QPSK transmitter (QPSK_TX.grc)](images/exp17-fig1.webp)

*Figure 17.1: Signal path of the QPSK transmitter (QPSK_TX.grc)*

**Table 17.3: Transmitter variables**

| **Variable**         | **Value**            | **Purpose**                                                                                                            |
|:---------------------|:---------------------|:-----------------------------------------------------------------------------------------------------------------------|
| tx_file              | tx_message.txt       | Text file to send, in the folder of the flowgraph.                                                                     |
| samp_rate            | 2 MS/s               | Sample rate of the flowgraph and the Deep Radio<sup>®</sup> Sink (2 MS/s is the lowest recommended rate of the transmitter’s SDR). |
| sps                  | 25                   | Samples per symbol, giving 80 ksym/s (Equation 17.1).                                                                  |
| excess_bw            | 0.35                 | Roll-off of the RRC pulse-shaping filter.                                                                              |
| carrier_mhz (slider) | 50–1700 MHz (866)    | Carrier frequency; over the air keep it in the licence-exempt 865–867 MHz band.                                        |
| tx_trim_khz (slider) | ±50 kHz (0)          | Fine trim of the carrier in 0.1 kHz steps, for example to cancel the crystal offset between the two radios.            |
| center_freq          | 866 MHz              | carrier_mhz × 10^6^ + tx_trim_khz × 10^3^: the frequency given to the Deep Radio<sup>®</sup> Sink.                                 |
| tx_vga (slider)      | 0–47 dB (30)         | Transmit gain of the Deep Radio<sup>®</sup> Sink; it can be changed while the flowgraph runs.                                      |
| coding (chooser)     | Off                  | Optional channel coding of the frames (Part G). Leave it Off until then; it must be the same at the receiver.          |
| qpsk                 | Constellation Object | Points `[-1-1j, -1+1j, 1+1j, 1-1j]`, symbol map `[0, 1, 3, 2]`, rotational symmetry 4, amplitude normalisation.        |

**Table 17.4: Transmitter blocks**

| **Block**                       | **What it does**                                                                                                                                                                                                                                                                                             |
|:--------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| File Source                     | Reads tx_file byte by byte (Type: byte) and starts again at the beginning when it reaches the end (Repeat: Yes). **Add begin tag** is set to pmt.intern("file_start"), which marks the first byte of every pass through the file. Text has plenty of bit transitions for the clock recovery at the receiver. |
| Frame Builder (Embedded Python) | Cuts the bytes into frames of 64 text bytes, each with the access code, the header and the CRC-32 of Table 16.2. It finds the start and the length of the file from the file_start tags, so the header is right whichever file the File Source reads.                                                        |
| Constellation Modulator         | Splits each byte into four dibits (most significant first), applies the Gray map and differential encoding (Differential: True), maps each code to a constellation point, and shapes the symbols with an RRC filter at 25 samples per symbol and α = 0.35.                                                   |
| Multiply Const                  | Multiplies the signal by 0.5. RRC filtering produces peaks above the amplitude of the constellation points; scaling keeps them below 1.0 so the transmitter’s digital-to-analogue converter does not clip.                                                                                                   |
| Deep Radio<sup>®</sup> Sink                 | Sends the samples to the SDR of the Deep Radio<sup>®</sup> Transmitter: Sample Rate samp_rate (2 MS/s), Center Frequency center_freq (866 MHz), Gain tx_vga.                                                                                                                                                             |
| QT GUI Time Sink                | Shows the I and Q parts of the transmitted baseband signal.                                                                                                                                                                                                                                                  |

## The receiver flowgraph

Figure 17.2 shows the signal path of `qpsk_Rx.grc`. A QT GUI Frequency Sink shows the received spectrum, and a QT GUI Constellation Sink shows the symbols after the Costas loop.

![Signal path of the QPSK receiver (qpsk_Rx.grc)](images/exp17-fig2.webp)

*Figure 17.2: Signal path of the QPSK receiver (qpsk_Rx.grc)*

**Table 17.5: Receiver variables and controls**

| **Variable**         | **Value**         | **Purpose**                                                                                                                              |
|:---------------------|:------------------|:-----------------------------------------------------------------------------------------------------------------------------------------|
| samp_rate            | 1.92 MS/s         | Sample rate of the Deep Radio<sup>®</sup> Receiver.                                                                                                  |
| carrier_mhz (slider) | 50–1700 MHz (866) | Must match the transmitter; center_freq = carrier_mhz × 10^6^.                                                                           |
| rx_offset            | 250 kHz           | The receiver is tuned 250 kHz below the carrier, so that its own DC spike (at the tuned frequency) falls outside the signal.             |
| decim                | 4                 | Decimation: 1.92 MS/s to 480 kS/s.                                                                                                       |
| sym_rate             | 80 ksym/s         | Must match the transmitter (2 MS/s ÷ 25).                                                                                                |
| sps                  | 6                 | Samples per symbol at the receiver, calculated from the variables above (Equation 17.7).                                                 |
| excess_bw            | 0.35              | Must match the transmitter.                                                                                                              |
| xlate_taps           | —                 | Low-pass filter taps: cut-off 100 kHz, transition width 50 kHz.                                                                          |
| rrc_taps             | —                 | Polyphase RRC taps for the clock synchroniser: 32 filters, 11 × sps × 32 taps.                                                           |
| nfilts               | 32                | Number of filters in the polyphase filter bank.                                                                                          |
| loop_bw              | 2π/100            | Loop bandwidth of the FLL, clock synchroniser and Costas loop.                                                                           |
| rf_gain (slider)     | 0–49.6 dB (20)    | Receiver gain.                                                                                                                           |
| fine_tune (slider)   | ±50 kHz (0)       | Trims the frequency offset between the transmitter and receiver in 100 Hz steps.                                                         |
| ref_file             | tx_message.txt    | Optional copy of the transmitted file, used to count the bit errors if it has the same length; otherwise the CRC-checked bytes are used. |
| rx_file              | rx_message.txt    | File in which the received text is saved, in the folder of the flowgraph.                                                                |
| Reset BER (button)   | –                 | Sets the error counters back to zero, for example after changing the gain.                                                               |
| coding (chooser)     | Off               | Must match the transmitter. Leave it Off until Part G.                                                                                   |

**Table 17.6: Receiver blocks**

| **Block**                               | **What it does**                                                                                                                                                                                                                                                                                                     |
|:----------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Deep Radio<sup>®</sup> Source                       | Receives from the Deep Radio<sup>®</sup> Receiver: Sample Rate samp_rate (1.92 MS/s), Center Frequency center_freq − rx_offset (865.75 MHz), Gain rf_gain. The signal appears 250 kHz above the tuned frequency.                                                                                                                 |
| Frequency Xlating FIR Filter            | Shifts the signal from +250 kHz (plus fine_tune) down to 0 Hz, removes everything outside ±100 kHz, and decimates by 4 to 480 kS/s.                                                                                                                                                                                  |
| AGC                                     | Automatic gain control: scales the signal to a constant average amplitude of 1, so the loops that follow behave the same whatever the received power.                                                                                                                                                                |
| FLL Band-Edge                           | Coarse frequency correction. It compares the energy at the upper and lower band edges of the RRC spectrum and shifts the signal until they are equal, which centres it on 0 Hz.                                                                                                                                      |
| Polyphase Clock Sync                    | Symbol timing recovery. Its 32 RRC filters, at slightly different delays, act as the matched filter; the loop picks the filter that samples each symbol at its peak and outputs one sample per symbol.                                                                                                               |
| Costas Loop                             | Order 4: removes the remaining frequency and phase error, so the four points stop rotating. It locks with a 90° ambiguity (Equation 17.5).                                                                                                                                                                           |
| Constellation Decoder                   | Chooses the nearest constellation point for each symbol and outputs its index (0 to 3).                                                                                                                                                                                                                              |
| Differential Decoder                    | Modulus 4: outputs the difference between successive indices, which removes the 90° ambiguity of the Costas loop.                                                                                                                                                                                                    |
| Map                                     | Undoes the Gray mapping with `[0, 1, 3, 2]` (this map is its own inverse), giving the original dibit values.                                                                                                                                                                                                         |
| Unpack K Bits                           | k = 2: splits each dibit into two bits, most significant first, as at the transmitter.                                                                                                                                                                                                                               |
| Text Receiver and BER (Embedded Python) | Finds the access code in the bit stream, reads the header and the text, checks the CRC-32, puts the text back in order and saves it to rx_file twice a second, and counts the bit errors (Equation 17.8) against ref_file or the CRC-checked bytes. A status line under the controls shows the latest received text. |
| QT GUI Number Sink                      | Shows the BER since the start (or since Reset BER), the BER of the last 100 frames, the number of frames received, the percentage of frames with a CRC error, the percentage of the text file received correctly and the BER before decoding, which equals the first value when coding is Off.                       |

### How the receiver works, step by step

The receiver has to undo, one at a time, everything that happened to the signal between the transmitter’s Constellation Modulator and the receiver’s ADC: the carrier frequency (and its error), the unknown signal level, the unknown symbol timing and the unknown carrier phase. Each stage below removes one of these, and hands a cleaner signal to the next.

**Stage 1 – Offset tuning (Deep Radio<sup>®</sup> Source).** The Deep Radio<sup>®</sup> Source is tuned to 865.75 MHz, 250 kHz below the carrier. In its baseband output, the QPSK signal is therefore centred at +250 kHz, plus the small crystal offset Δ*f* of Equation (17.6):

$$r[n] = s[n]\, e^{\,j2π (250\,\mathrm{kHz} + Δf)\, n/f_{s}} + \text{DC offset} + \text{noise}\tag{17.9}$$ The receiver’s own DC spike sits at 0 Hz, 250 kHz away from the signal, so it does not disturb the symbols. The QT GUI Frequency Sink shows this raw spectrum, with its centre labelled 865.75 MHz: the signal is the flat-topped block at 866 MHz and the spike is at the centre.

**Stage 2 – Channel selection and decimation (Frequency Xlating FIR Filter).** This block does three things in one: it multiplies the samples by *e*^−*j*2π*f*~x~*n*/*f*~s~^, with *f*~x~ = rx_offset + fine_tune, which moves the signal from +250 kHz to 0 Hz; it low-pass filters the result with the xlate_taps filter (pass band up to 100 kHz, transition 50 kHz); and it keeps only every fourth output sample:

$$y[m] = \sum_{k} h[k]\; r[4m-k]\; e^{-j2π f_{x}(4m-k)/f_{s}}\tag{17.10}$$ The signal extends ±54 kHz around 0 Hz (Equation 17.3), so the 100 kHz pass band leaves about 46 kHz of margin for any frequency offset not yet corrected. After decimation the sample rate is 480 kS/s, whose band of ±240 kHz is wider than the filter’s stop band, so nothing aliases into the signal. The DC spike, now at −250 kHz, is removed by the filter.

**Stage 3 – Level control (AGC).** The received power depends on the transmit gain, the distance and the receiver gain. The AGC multiplies the signal by a gain that is adjusted slowly (rate 10^−4^, so it settles over about 10^4^ samples, or about 20 ms) until the average amplitude is 1. The three loops that follow all contain gains that depend on the signal amplitude; with the AGC in front of them, they behave the same whatever the received signal level.

**Stage 4 – Coarse frequency correction (FLL Band-Edge).** An RRC-shaped signal has a spectrum with two sloping edges, at ±*R*~s~(1 + α)/2 = ±54 kHz. The FLL (frequency-locked loop) passes the signal through two narrow band-edge filters, one on each edge, and compares their output powers:

$$e_{\mathrm{FLL}} = |y_{\mathrm{upper}}|^{2} - |y_{\mathrm{lower}}|^{2}\tag{17.11}$$ If the signal is shifted upwards, more power falls in the upper filter and the error is positive; the loop then shifts the signal down with its own oscillator, until the two powers are equal and the signal is centred on 0 Hz. This works without knowing the symbols or their timing, which is why it comes first. The FLL removes most of the frequency offset, but it leaves a small residual error, so the constellation would still rotate slowly at this point.

**Stage 5 – Matched filtering and symbol timing (Polyphase Clock Sync).** The signal now has 6 samples per symbol, but the receiver does not know which instants are the centres of the symbols. The Polyphase Clock Sync holds 32 copies of the RRC matched filter (2112 taps in all), each delayed by 1/32 of a sample from the next. Filtering with the RRC matched filter turns each RRC pulse into a raised-cosine pulse, which is free of intersymbol interference at its peak (see [Experiment 15](exp15-matched-filter-detection-of-bpsk-symbols.md)). The loop measures the slope of the matched-filter output at the current sampling instant: if the slope is positive the sample is early, and if it is negative it is late. It then moves to a filter with more or less delay, and outputs one sample per symbol (80 kS/s), each taken at the peak of its pulse.

**Stage 6 – Phase locking (Costas Loop).** At one sample per symbol, the remaining problem is the slowly rotating carrier phase φ left by the FLL. For QPSK (order 4), the Costas loop estimates the phase error of each symbol *z* = *x* + *jy* from the sign of each part:

$$e_{\mathrm{Costas}} = \operatorname{sgn}(x)\, y - \operatorname{sgn}(y)\, x\tag{17.12}$$ This error is zero when the symbol lies exactly on a diagonal, and it changes sign as the symbol moves either side of it. A second-order loop rotates the signal to drive the error to zero, removing both the residual frequency and the phase. The QT GUI Constellation Sink is connected here: when the loop is locked, it shows four compact clusters. Because the error is zero on all four diagonals, the loop can lock with the constellation in any of four rotations (Equation 17.5).

**Stage 7 – Decisions (Constellation Decoder).** Each symbol is replaced by the index (0 to 3) of the nearest constellation point. At this point, a rotated lock has added the same unknown number *r* to every index (modulo 4).

**Stage 8 – Differential decoding (Differential Decoder).** The block outputs (*i*~k~ − *i*~k−1~) mod 4, which recovers the code *c*~k~ and cancels *r* (Equation 17.5).

**Stage 9 – From codes to bits (Map, Unpack K Bits).** The Map block undoes the Gray mapping, turning each code back into the dibit value *d*. Unpack K Bits splits it into two bits, most significant first, as the Constellation Modulator took them from each byte.

**Stage 10 – Frames, text and BER (Text Receiver and BER).** The block slides the 64-bit access code along the bit stream and stops where at most 4 bits differ: this marks the start of a frame, and so the start of every byte in it. It packs the next 80 bits into the header and checks it; a damaged header means a false match or a damaged frame, and the search goes on. It then packs the 64 text bytes and the CRC-32. The text is written into a copy of the file at the position given by the header; a frame that fails the CRC check is used only for bytes not yet received in a correct frame, so errors in the text remain visible until a correct copy arrives. Bytes not yet received are shown as “\_”. Finally, the 512 text bits are compared with the bits that were sent, and the errors and bits are added to the counters of Equation (17.8). The bits that were sent come from ref_file when it has the same length as the transmitted file. Otherwise a frame that passes its CRC check counts as error-free, and a frame that fails it is compared with the bytes already received in correct frames; bytes not yet received correctly are left out of the count.

### Worked example: receiving the letter “H”

The letter “H” is the byte 0x48 = 01001000, which the transmitter splits into the dibits 01, 00, 10, 00. Table 17.7 follows these four symbols from the transmitter to the receiver output. The transmitter starts from index 0, and the receiver’s Costas loop has locked rotated by 180° (*r* = 2), so every received index is 2 more (modulo 4) than the transmitted one, including the previous index, which becomes 2.

**Table 17.7: The letter “H” through the transmitter and the receiver**

| **Dibit sent** | **Code *c*** | **TX index *i*** | **TX point** | **RX index (*r* = 2)** | **Diff. decoder** | **Map → bits** |
|:---------------|:-------------|:-----------------|:-------------|:-----------------------|:------------------|:---------------|
| (previous)     | –            | 0                | −1−*j*       | 2                      | –                 | –              |
| 01             | 1            | 1                | −1+*j*       | 3                      | 3 − 2 = 1         | 1 → 01         |
| 00             | 0            | 1                | −1+*j*       | 3                      | 3 − 3 = 0         | 0 → 00         |
| 10             | 3            | 0                | −1−*j*       | 2                      | 2 − 3 = 3 (mod 4) | 2 → 10         |
| 00             | 0            | 0                | −1−*j*       | 2                      | 2 − 2 = 0         | 0 → 00         |

Although every received point is rotated by 180°, the receiver outputs 01 00 10 00, which is the letter “H”. If the receiver had decided the absolute indices instead (3, 3, 2, 2), it would have output the wrong dibits.

### Reading the receiver displays

-   **RX spectrum (before Stage 2):** a flat-topped block about 108 kHz wide at 866 MHz, with sloping edges from the RRC shaping, and the receiver’s DC spike 250 kHz to its left. The height of the block above the noise floor is the SNR in the channel bandwidth.

-   **Bit error rate and frames (after Stage 10):** with the receiver locked, the frame count rises by about 233 per second and the text file reaches 100 % within a fraction of a second; at a good signal level the BER stays at 0. A frame count that does not rise means the access code is not found: the receiver is not locked.

-   **Constellation (after Stage 6):** a spinning ring means the frequency error is larger than the loops can pull in (adjust fine_tune); a ring that collapses into four clusters means the receiver is locked; the size of the clusters shows the noise. Four clusters that are smeared along lines through the origin would show a timing problem, and a cloud with no structure means the signal is too weak or absent.

## Procedure

Keep a copy of the transmitted file, `tx_message.txt`, in the folder of the receiver flowgraph (ref_file). Without it the receiver can measure the BER only once every part of the file has arrived in a frame that passes its CRC, which may never happen at a high BER.

### Part A: Start the transmitter

1.  Connect the antennas to the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver, and place them a few metres apart.

2.  Open `QPSK_TX.grc` in YESDR Studio. Run it and check that the **Carrier frequency** slider is at 866 MHz and the **TX VGA gain** slider at 30 dB. The YESDR Studio banner is at the top of the window.

3.  The **TX baseband** window shows the I and Q parts of the transmitted signal: smooth RRC-shaped waveforms that stay between −1 and +1.

### Part B: Start the receiver and lock on to the signal

1.  Open `qpsk_Rx.grc` in YESDR Studio (in a second window) and run it.

2.  In the **RX spectrum** plot, find the QPSK signal: a flat-topped block about 108 kHz wide, 250 kHz to the right of the centre of the plot. The spike at the centre of the plot is the receiver’s DC offset, which the offset tuning keeps away from the signal.

3.  Adjust **rf_gain** so that the signal is well above the noise floor (20–30 dB) but the noise floor does not rise and no extra copies of the signal appear.

4.  Look at the **Constellation (4 dots = locked)** plot. If the points form a spinning ring, the frequency offset is too large for the loops: move **fine_tune** in 100 Hz steps (try both directions, up to a few kilohertz) until the ring collapses into four clusters.

5.  When four steady clusters appear, the receiver has locked frequency, timing and phase. Note their position: they may sit on the diagonals rotated by any multiple of 90°.

### Part C: Check the received text and the BER

1.  Look at the **Bit error rate and frames** display and at the status line under the controls. When the receiver is locked, the frame count rises steadily, the text file reaches 100 % received, and the status line shows the latest text, for example `"... the Frame Builder and sent over the air ..."`.

2.  Press **Reset BER** and wait at least 10 s (1.6 million bits). With a good signal the BER since the start and the percentage of frames with a CRC error are 0.

3.  In a terminal, go to the folder of the receiver flowgraph, look at the received text and compare it with the transmitted file:

```bash
$ cat rx_message.txt
$ cmp rx_message.txt tx_message.txt && echo "identical"
```

1.  To send another file, edit `tx_message.txt`, or set the variable **tx_file** of the transmitter to another file (up to about 4 GB; plain text is easiest to read). Restart both flowgraphs. The receiver needs no copy of the file: the status line says whether the BER is measured against ref_file or against the CRC-checked bytes. Both give the same BER, except that the CRC-checked bytes cannot be used before a correct frame of each part of the file has arrived, which matters only at a very high BER.

### Part D: Explore the receiver

1.  Move **fine_tune** away from its best value. Note how far it can be moved before the constellation starts to spin: this is the pull-in range of the FLL and the Costas loop.

2.  Stop the receiver, set **rx_offset** to 0 and run it again. Observe the DC spike in the middle of the signal and its effect on the constellation.

3.  Stop the transmitter for a few seconds and start it again. Observe that the receiver locks again, possibly with the constellation rotated by a different multiple of 90°, but the frames are found again within a few milliseconds and the BER stays at 0.

### Part E: BER and frame error rate without coding

1.  Set the TX VGA gain back to 30 dB and leave rf_gain where you set it in Part B for the rest of the experiment, so that only the transmit power changes.

2.  Reduce the **TX VGA gain** in steps of 5 dB. At each step press Reset BER, wait until at least 1 million bits have been counted (about 10 s; more when the BER is below 10^−5^), and record in Table 17.9 the BER since the start, the frames with a CRC error and the percentage of the file received.

3.  When errors begin, go on in steps of 1 or 2 dB until the receiver loses lock or the BER exceeds 10^−2^.

4.  For each BER, calculate the frame error rate that Equation (17.16) predicts and compare it with the measured percentage of frames with a CRC error.

**Table 17.9: QPSK link without coding**

| **tx_vga (dB)** | **BER** | **CRC errors, measured (%)** | **FER from Eq. (17.16) (%)** | **File received (%)** | ***E*~b~/*N*~0~ from Fig. 17.3a (dB)** |
|:----------------|:--------|:-----------------------------|:-----------------------------|:----------------------|:---------------------------------------|
| 30              |         |                              |                              |                       |                                        |
|                 |         |                              |                              |                       |                                        |
|                 |         |                              |                              |                       |                                        |
|                 |         |                              |                              |                       |                                        |
|                 |         |                              |                              |                       |                                        |
|                 |         |                              |                              |                       |                                        |
|                 |         |                              |                              |                       |                                        |

### Part F: Estimate *E*~b~/*N*~0~

1.  For each BER between 10^−5^ and 10^−1^ in Table 17.9, read the *E*~b~/*N*~0~ that gives it from the uncoded curve of Figure 17.3a, or solve Equations (17.14) and (17.15), and write it in the last column.

2.  Plot the estimated *E*~b~/*N*~0~ against tx_vga. By Equation (17.13) the points should lie close to a line of slope 1 dB per dB. Where do they depart from it, and why might the transmit gain not change the output power exactly as set?

### Part G: Add channel coding

1.  Stop both QPSK flowgraphs, set **Channel coding** to *Rate 1/2 convolutional code, K = 7* at the transmitter and at the receiver, and run both again with tx_vga at 30 dB. The frame count now rises about half as fast (Table 17.8) and the status line shows the BER before and after decoding.

2.  Repeat the steps of Part E with the same values of tx_vga, and record in Table 17.10 the BER before decoding, the BER after decoding, the frames with a CRC error and the percentage of the file received. Wait longer at each step: the coded link counts only half as many text bits per second.

3.  Find the lowest tx_vga at which the file is still received completely, with and without coding. The difference is the coding gain of your link in decibels.

**Table 17.10: QPSK link with the rate-1/2, K = 7 code**

| **tx_vga (dB)** | **BER before decoding** | **BER after decoding** | **CRC errors (%)** | **File received (%)** |
|:----------------|:------------------------|:-----------------------|:-------------------|:----------------------|
| 30              |                         |                        |                    |                       |
|                 |                         |                        |                    |                       |
|                 |                         |                        |                    |                       |
|                 |                         |                        |                    |                       |
|                 |                         |                        |                    |                       |
|                 |                         |                        |                    |                       |
|                 |                         |                        |                    |                       |

## Conclusion

A complete QPSK link can be built from the standard YESDR Studio blocks. The transmitter needs only a source, the Constellation Modulator and an SDR sink. Two small Embedded Python blocks add frames with an access code, which let the receiver rebuild the text file and measure the BER. The receiver must undo the effects of the channel and the hardware in stages: offset tuning avoids the DC spike, the Frequency Xlating FIR Filter selects and decimates the channel, the AGC fixes the level, the FLL Band-Edge corrects the coarse frequency offset, the Polyphase Clock Sync matched-filters the signal and finds the symbol timing, and the Costas loop locks the phase. Differential coding removes the 90° ambiguity of the Costas loop, and Gray mapping keeps most symbol errors to a single bit error. The BER of the link follows the theory: it depends on *E*~b~/*N*~0~, falls steeply as the transmit power rises, and is doubled by differential decoding, while the frame error rate, which decides whether text arrives, grows much faster than the BER. A rate-1/2 convolutional code with an interleaver and Viterbi decoding trades half the bit rate for about 2 dB of coding gain at a frame error rate of 1 %, and lets the file arrive at a transmit power where the uncoded link fails.
