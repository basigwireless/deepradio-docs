# Experiment 24: OFDM Receiver: Synchronisation, Channel Estimation and Equalisation

!!! info "From the book"
    Part VII, Multicarrier Communications: OFDM and OTFS. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To type a text message, send it as one OFDM frame from the Deep Radio<sup>®</sup> Transmitter, and receive and decode it with the Deep Radio<sup>®</sup> Source: finding the frame, removing the frequency offset, measuring and equalising the channel on every subcarrier, and turning the QPSK decisions back into text.

## What you will learn

-   How an OFDM frame is built: subcarriers, pilots, cyclic prefix and a preamble

-   How a text message becomes bits, QPSK symbols on 44 subcarriers, and then a time signal

-   Why the bits are scrambled before transmission

-   How a receiver finds a frame in noise, estimates the frequency offset from two identical preamble copies, and measures the channel H(k)

-   How equalisation with the preamble and phase correction with the pilots give a clean QPSK constellation

-   How to read the receiver displays: the equalised constellation, \|H(k)\|, the received frame and the decoded text

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver (the Deep Radio<sup>®</sup> Source), with antennas or a cable and a 30–40 dB attenuator. **Software:** YESDR Studio with the Deep Radio<sup>®</sup> blocks, and the two flowgraphs `OFDM_TX.grc` and `OFDM_RX.grc`. [Experiment 23](exp23-ofdm-fundamentals-subcarriers-ifft-and-cyclic-prefix.md) introduced OFDM and its spectrum, and [Experiment 17](exp17-qpsk-link-synchronisation-and-ber-measurement.md) sent QPSK symbols over the air; this experiment puts the two together into a complete message link.

## The flowgraphs

### Transmitter: OFDM_TX

Figure 24.5 is the transmitter flowgraph. A **QT GUI Message Edit Box** holds the message (Hello Deep Radio<sup>®</sup> by default); type a new message and press Enter to send it to the **OFDM Message Sender**, an Embedded Python block, which builds the frame. The **SEND** push button starts one frame. The block outputs zeros until SEND is pressed, and then one frame followed by silence for the rest of the 1 ms period. In the **Continuous** mode of the Transmit mode chooser it repeats the frame every millisecond, and rebuilds it when the text changes. The output is scaled by 0.7 (the frame is already normalised to a peak of 0.9) and sent to the **Deep Radio<sup>®</sup> Sink** at 2 MS/s and 866 MHz. A **Complex to Mag** block and a **QT GUI Time Sink** show the last transmitted frame, and a **QT GUI Frequency Sink** the transmitted spectrum, which is most useful in Continuous mode.

![Transmitter flowgraph (OFDM_TX)](images/exp24-fig1.webp)

*Figure 24.5: Transmitter flowgraph (OFDM_TX)*

The frame is built in a few lines. The helper `ofdm_symbol()` implements Equation (24.2), and `frame()` adds the cyclic prefixes and the preamble:

```python
N, CP = 64, 16
ACTIVE = [k for k in range(-24, 25) if k != 0]       # 48 used subcarriers, DC empty
PILOTS = [-21, -7, 7, 21]                            # known +1 in every data symbol
DATA   = [k for k in ACTIVE if k not in PILOTS]      # 44 data subcarriers (QPSK)
NSYM   = 4                                           # data symbols per frame
BYTES  = NSYM * len(DATA) * 2 // 8                   # 44 bytes: length byte + 43 chars

def ofdm_symbol(values):                 # dict: subcarrier -> complex value
    X = np.zeros(N, dtype=complex)
    for k, v in values.items():
        X[k % N] = v
    return np.fft.ifft(X) * N / np.sqrt(len(ACTIVE))   # unit average power

def message_bits(msg):
    data = msg.encode('ascii', 'replace')[:BYTES - 1]
    raw = bytes([len(data)]) + data               # length byte + text
    raw = raw + bytes(BYTES - len(raw))           # padding
    return np.unpackbits(np.frombuffer(raw, dtype=np.uint8)) ^ SCRAMBLE

def frame(msg):
    p = ofdm_symbol(PRE)                          # known preamble symbol
    out = [p[-CP:], p, p]                         # CP + two identical copies
    bits = message_bits(msg).reshape(NSYM, len(DATA), 2)
    for m in range(NSYM):
        vals = {k: 1.0 + 0j for k in PILOTS}      # pilots = +1
        for i, k in enumerate(DATA):
            vals[k] = qpsk(bits[m, i, 0], bits[m, i, 1])
        s = ofdm_symbol(vals)
        out += [s[-CP:], s]                       # CP + data symbol
    return np.concatenate(out)
```

### Receiver: OFDM_RX

Figure 24.6 is the receiver flowgraph. The **Deep Radio<sup>®</sup> Source** (1.92 MS/s) feeds a **DC Blocker** (length 128). A **Multiply** by a complex tone from the **Signal Source** at −(Coarse frequency correction) moves the signal by the coarse offset. A **Rational Resampler** with interpolation 25 and decimation 24 converts 1.92 MS/s to 2 MS/s, the rate at which the frame was built. A **Noise Source** and **Add** let you add Gaussian noise of a chosen amplitude. The sum goes to the **OFDM Frame Detector**, to a **Complex to Mag** and **QT GUI Time Sink** that show \|*r*(*t*)\| of the last frame, and to a **QT GUI Frequency Sink**.

![Receiver flowgraph (OFDM_RX)](images/exp24-fig2.webp)

*Figure 24.6: Receiver flowgraph (OFDM_RX)*

The **OFDM Frame Detector** is an Embedded Python block with two stream outputs and a message port. Output 0 repeats the 176 equalised data points of the last frame, which **Keep 1 in N** (N = 49) slows down for the **QT GUI Constellation Sink** (176 points). Output 1 repeats the 64 values of \|*H*(*k*)\|; **Stream to Vector** (64), **Keep 1 in N** (N = 500, vector length 64) and a **QT GUI Vector Sink** (x axis from −32, step 1) plot it. The message port **info** sends the text line, with the decoded message, offset and SNR, to a second **QT GUI Message Edit Box**, labelled Received. The core of the decoder is Equations (24.4) to (24.9):

```python
# frequency offset from the two preamble copies (Equation 24.4)
a, c = r[t1:t1 + N], r[t1 + N:t1 + 2 * N]
cfo = np.angle(np.sum(c * np.conj(a))) * FS / (2 * np.pi * N)
rc = r[t1:] * np.exp(-2j * np.pi * cfo * np.arange(len(r) - t1) / FS)   # remove it

# channel from the preamble (Equation 24.6); FFT windows start b = 4 samples inside the CP
H[ks] = (P1[ks] + P2[ks]) / 2 / X

for m in range(NSYM):
    s = 2 * N + m * (CP + N) + CP - b                  # start of data symbol m
    Y = np.fft.fft(rc[s:s + N])
    Z = {k: Y[k % N] / H[k % N] for k in ACTIVE}       # equalise (24.7)
    cpe = np.angle(sum(Z[k] for k in PILOTS))          # pilots are +1 (24.8)
    for k in DATA:
        z = Z[k] * np.exp(-1j * cpe)
        bits += [int(z.real > 0), int(z.imag > 0)]     # Gray QPSK decisions (24.9)

text, n = bits_to_text(bits)      # descramble, then length byte + text
```

The received text line reads, for example, `Frame 3: "Hello Deep Radio" frequency offset +6024 Hz (removed) SNR 15.5 dB peak/noise ...`. The **peak/noise** number is the largest sample of the frame over the noise level; it shows how far above the threshold the frame is.

**Controls of the two flowgraphs**

| **Control**                      | **Options / range**                                                   | **Meaning**                                                                                      |
|:---------------------------------|:----------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------|
| Message (TX)                     | up to 43 characters                                                   | Type the text and press Enter. The text is printed in the terminal when it changes.              |
| SEND (TX)                        | push button                                                           | Sends one frame with the current text.                                                           |
| Transmit mode (TX)               | Single frame on each SEND click, or Continuous (one frame every 1 ms) | Continuous repeats the frame; use it to look at the spectrum and to set up the receiver.         |
| Centre frequency (TX, RX)        | 70 MHz – 1.7 GHz (866 MHz)                                            | Must be the same on both. Use the licence-exempt 865–867 MHz band.                               |
| TX VGA gain (TX)                 | 0 – 47 dB (20)                                                        | Transmit gain. Keep it low, and use an attenuator when the radios are connected by a cable.      |
| RX gain (RX)                     | 0 – 49 dB (30)                                                        | Receiver gain.                                                                                   |
| Coarse frequency correction (RX) | −50 to +50 kHz (−16 kHz)                                              | Brings the offset between the radios inside ±15.6 kHz. Adjust until the printed offset is small. |
| Added noise amplitude (RX)       | 0 – 0.5                                                               | Gaussian noise added after the resampler.                                                        |
| Detection threshold (RX)         | 1.5 – 20 times the noise level (4)                                    | Level at which the frame search starts; lower finds weaker frames but gives more false alarms.   |

The same legal notice applies as in the other transmit experiments: use the licence-exempt 865–867 MHz band at low power, or connect the radios by a cable with a 30–40 dB attenuator.

### How the receiver works, step by step

The receiver of Figure 24.6 has a short front end built from standard blocks, and an OFDM Frame Detector that does the rest. The steps, in order, are:

**Step 1 – Capture and DC removal (Deep Radio<sup>®</sup> Source, DC Blocker).** The source receives at 1.92 MS/s; the DC Blocker (length 128) removes the receiver’s DC offset, which would otherwise fall on the empty subcarrier *k* = 0.

**Step 2 – Coarse frequency correction (Signal Source, Multiply).** Multiplying by a tone at −(Coarse frequency correction) removes most of the offset between the two radios, bringing it inside the ±15.6 kHz range that the preamble can measure (Equation 24.5).

**Step 3 – Rate conversion (Rational Resampler).** The frame was built at 2 MS/s, so that its 64-point FFT gives subcarriers 31.25 kHz apart (Equation 24.1). The resampler converts 1.92 MS/s × 25/24 = 2 MS/s, so that each OFDM symbol again spans exactly 64 + 16 samples.

**Step 4 – Test noise (Noise Source, Add).** Optional Gaussian noise lowers the SNR.

**Step 5 – Finding the frame (OFDM Frame Detector).** The detector waits until the signal exceeds the detection threshold (a multiple of the noise level), then correlates the samples with the known preamble symbol, a matched filter that gives two equal peaks 64 samples apart, one for each copy. The first peak marks the start of the frame.

**Step 6 – Fine frequency correction (Equation 24.4).** The two preamble copies are identical, so the phase turn between them gives the remaining offset, which is then removed from the whole frame.

**Step 7 – FFT windows.** For each OFDM symbol the detector skips the cyclic prefix and takes a 64-sample FFT. Each window starts *b* = 4 samples before the end of the cyclic prefix, so that a small error in the frame timing still keeps the window inside the symbol. Starting early only adds a linear phase across the subcarriers, which the channel estimate absorbs because it is measured with the same window.

**Step 8 – Channel estimate and equalisation (Equations 24.6 and 24.7).** The FFTs of the two preamble copies are averaged and divided by the known preamble values, giving the channel *H*~k~ of each used subcarrier. Each data subcarrier is then divided by its *H*~k~, which undoes the gain and phase of the channel on that subcarrier. The Vector Sink plots \|*H*(*k*)\|.

**Step 9 – Common phase correction (Equation 24.8).** A small phase drift remains between the preamble and each data symbol, the same for all subcarriers of the symbol. The four pilots, which always carry +1, measure it, and it is removed from the 44 data subcarriers.

**Step 10 – Decisions and text (Equation 24.9).** The signs of the real and imaginary parts of each of the 44 × 4 = 176 data values give 352 bits. They are descrambled and packed into 44 bytes; the first byte gives the length of the text, and the following bytes are the message, sent through the **info** port to the Received box together with the offset and the SNR.

**Displays.** The Constellation Sink shows the 176 equalised data values of the last frame (four clusters), the Vector Sink shows \|*H*(*k*)\|, the Time Sink shows \|*r*(*t*)\| of the frame, and the Frequency Sink the received spectrum.

## Procedure

1.  Open both flowgraphs. Set both **Centre frequencies** to 866 MHz, the **TX VGA gain** to a low value (about 20 dB), and connect the radios by a cable with a 30–40 dB attenuator, or place the antennas a metre apart.

2.  Run the receiver, then the transmitter. Set the **Transmit mode** to Continuous. The spectrum of the transmitter should be a flat-topped block about 1.5 MHz wide with a small gap at the centre (the empty DC subcarrier).

3.  On the receiver, watch the \|*r*(*t*)\| display and the Received box. Adjust the **Coarse frequency correction** until frames are decoded and the printed offset is a few kilohertz or less. Adjust the **RX gain** so that the **peak/noise** number is well above the threshold, without overloading the receiver.

4.  Look at the constellation: the 176 points should collect around the four QPSK points, and the \|*H*(*k*)\| plot should show the channel, nearly flat for a cable and rippled in a room.

5.  Return to **Single frame on each SEND click**. Type a new message in the transmitter box, press Enter, then press **SEND**. The Received box should show the message. Try a one-character message, a 43-character message and a 50-character message, and note what the receiver does with the last.

6.  Look at the last transmitted frame on the transmitter time sink: the preamble is 72 µs long and the four data symbols follow, 160 µs in all. Compare the peak-to-average ratio with Figure 23.2.

7.  Raise the **Added noise amplitude** in steps. Note the SNR that is printed, and the noise level at which the message first contains wrong characters (a bad frame line may appear), and at which frames are no longer found. Lower the **Detection threshold** and see whether weaker frames are found.

8.  Move the antennas, or walk around, while sending in Continuous mode, and watch \|*H*(*k*)\| change. Note how the ripple in \|*H*(*k*)\| relates to the number of paths.

9.  Move the **Coarse frequency correction** away from its best value in 5 kHz steps, up to ±20 kHz. Note the offset that the receiver reports, and the point where it stops decoding correctly; compare it with Equation (24.5).

## Conclusion

OFDM turns a wideband channel into 48 narrow ones, each seen by the receiver as one complex gain, so a single division per subcarrier removes the channel, however much multipath there is, provided the echoes stay inside the cyclic prefix. A preamble of two identical symbols gives the frame position, the frequency offset (within ±15.6 kHz) and the channel; four pilots remove the phase drift; and a scrambler keeps the peak-to-average power down. Together they carry a 43-character text message in a 232 µs frame.
