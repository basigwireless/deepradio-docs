# Experiment 22: Chirp Spread Spectrum (LoRa-Style): Decoding below the Noise

!!! info "From the book"
    Part VI, Digital Communications. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To build a LoRa-style chirp spread spectrum (CSS) link, to send text messages with it at spreading factors 7 to 12, and to see how a receiver decodes packets whose power is far below the noise: how dechirping concentrates a whole symbol into one FFT bin, how the receiver finds time and frequency from a preamble of chirps, and how much sensitivity each step of the spreading factor buys and what it costs in bit rate and time on the air.

## What you will learn

-   What a chirp is, and how a symbol of SF bits is sent as one of 2^SF^ cyclic shifts of a chirp

-   How dechirping and an FFT demodulate a chirp, and why the processing gain lets a receiver work at an SNR of −20 dB

-   The trade between spreading factor, bandwidth, bit rate and sensitivity

-   Why a timing offset and a frequency offset look the same to an up-chirp, and how a down-chirp tells them apart

-   How Gray mapping, a Hamming code and a diagonal interleaver turn a wrong symbol into single bit errors that the code can correct

**Hardware:** the Deep Radio<sup>®</sup> Transmitter (HackRF) and Receiver (RTL-SDR) with antennas, or a cable with a 30–40 dB attenuator, or nothing for the simulation. **Software:** YESDR Studio with the Deep Radio<sup>®</sup> blocks and the flowgraphs `CSS_TX.grc`, `CSS_RX.grc` and `CSS_SIM.grc`. Over the air, use only 865–867 MHz at low power. The link is LoRa-style: it uses the modulation and the ideas of LoRa, but its packet format is simpler, so it does not talk to commercial LoRa devices.

## The flowgraphs

### Transmitter: CSS_TX

The **Chirp Spread Spectrum Sender**, an Embedded Python block, builds a packet from the text of the **Message** box and a packet number, every **Pause between packets**. It computes the phase of each chirp exactly (the integral of Equation 22.2), so the symbols join without a phase jump, and moves the chirps to the **chirp band centre** (default +300 kHz), away from the DC spike of the receiver. A **Multiply Const** (0.7), the **Deep Radio<sup>®</sup> Sink** (HackRF, 2 MS/s), a spectrum and a waterfall complete it; on the waterfall each packet shows the preamble as a row of rising lines, the down-chirps as falling lines, and the data as rising lines that start at different heights.

### Receiver: CSS_RX

The front end is that of [Experiment 26](exp26-live-video-streaming-over-ofdm.md): **Deep Radio<sup>®</sup> Source** (RTL-SDR, 1.92 MS/s), **DC Blocker**, coarse frequency correction, **Rational Resampler** 25/24 to 2 MS/s and added noise. The **Chirp Spread Spectrum Receiver** shifts the chirp band to 0 Hz, filters and decimates it to 4 samples per chip, and runs the search, synchronisation and decoding described above. Its output is the dechirped spectrum of the newest symbol window in dB above its average bin, shown by a **QT GUI Vector Sink**: a single peak when a chirp is present, noise otherwise. The **Receiver** box shows the packets received and lost, and the SNR and frequency offset of the last packet; the **Received messages** box shows the last six messages.

The heart of the receiver, in short:

```python
w = self._win(s, cfo)                       # N chips, frequency offset removed
S = np.abs(np.fft.fft(w * self.down)) ** 2  # dechirp: multiply by a down-chirp, FFT
k = int(np.argmax(S))                       # the symbol value
snr = (S[k] / noise_average - 1) / N        # SNR per chip, in the bandwidth

# preamble (up-chirps) and start of frame (down-chirps): split timing and frequency
diff = (k1 - k2 + N // 2) % N - N // 2      # k1 - k2 = 2 d
d = diff // 2                               # windows d chips late
c = k1 - d                                  # frequency offset in bins
```

### Simulation: CSS_SIM

The transmitter block and the receiver block connected through a **Throttle**, a frequency offset and added noise, with no radios. The **SNR** slider sets the SNR in the chirp bandwidth (the noise amplitude is computed from it, the bandwidth and the sample rate).

**Table 22.3: Flowgraphs and controls**

| **Flowgraph or control**    | **What it does**                                                                                                                             |
|:----------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------|
| `CSS_TX.grc`                | Chirp Spread Spectrum Sender, Deep Radio<sup>®</sup> Sink (HackRF), spectrum and waterfall                                                               |
| `CSS_RX.grc`                | RTL-SDR front end of [Experiment 26](exp26-live-video-streaming-over-ofdm.md), Chirp Spread Spectrum Receiver, dechirped spectrum, received spectrum and waterfall, status and messages |
| `CSS_SIM.grc`               | Sender and receiver with a simulated channel (frequency offset and noise), no radios                                                         |
| Message                     | Text of the packets (TX, SIM); a packet number is added                                                                                      |
| Spreading factor            | 7–12; must be the same at both ends                                                                                                          |
| Bandwidth                   | 125, 250 or 500 kHz; must be the same at both ends                                                                                           |
| Coding rate                 | 4/5, 4/6, 4/7 or 4/8 (TX, SIM); the receiver reads it from the header                                                                        |
| Chirp band centre           | Offset of the chirps from the centre frequency, the same at both ends (default +300 kHz)                                                     |
| Pause between packets       | Seconds between the end of one packet and the start of the next                                                                              |
| Detection threshold         | Peak / average bin needed to count a window as a preamble symbol (default 8)                                                                 |
| SNR, frequency offset (SIM) | The simulated channel                                                                                                                        |

## Procedure

### Part A: Below the noise (simulation)

1.  Run `CSS_SIM.grc` at SF 9, 125 kHz, CR 4/5. At an SNR of 0 dB, the messages arrive and the waterfall shows the chirps. Note the SNR and frequency offset that the receiver reports.

2.  Lower the SNR in steps of 2 dB. At what SNR do the chirps disappear from the waterfall? At what SNR do the first packets fail? Watch the dechirped spectrum: how far does the peak stand above the noise at each step?

3.  Repeat for SF 7, 10 and 12, and fill in Table 21.4. Compare with Table 21.1.

### Part B: Over the air

1.  Run `CSS_TX.grc` and `CSS_RX.grc` at 866 MHz, SF 9, 125 kHz, with a low TX gain. Set the coarse frequency correction of the receiver so that the reported frequency offset is within ±10 kHz.

2.  Lower the TX gain (or add attenuation, or raise the added noise of the receiver) until packets begin to fail. Note the reported SNR. Switch to SF 12 and lower it further: how much more attenuation does SF 12 tolerate?

### Part C: Trade-offs

1.  From the status line of the transmitter, note the time on the air of one packet at each SF and bandwidth. Explain the numbers with Equation (22.4).

2.  Set the receiver to a different SF from the transmitter. Does it receive anything? Why can two links with different SF share the same channel almost without disturbing each other?

3.  Change the coding rate to 4/8 and repeat Part A at SF 9. How many dB does the stronger code gain at a packet error rate of 10 %?

**Table 22.4: Your measurements**

| **SF** | **Bit rate** | **Air time of one packet** | **SNR at first failures (SIM)** | **SNR at first failures (air)** |
|:-------|:-------------|:---------------------------|:--------------------------------|:--------------------------------|
| 7      |              |                            |                                 |                                 |
| 9      |              |                            |                                 |                                 |
| 10     |              |                            |                                 |                                 |
| 12     |              |                            |                                 |                                 |

## Conclusion

A chirp spread spectrum symbol spreads SF bits over 2^SF^ chips of a full-bandwidth sweep; multiplying by a down-chirp gathers it back into one FFT bin with a processing gain of 10 log~10~ 2^SF^ dB, so packets are decoded 6.5 to 20 dB below the noise. Each step of the spreading factor gains about 2.5 dB of sensitivity and halves the bit rate. The preamble of up-chirps and the down-chirps of the start of frame let the receiver separate time and frequency, which along a chirp are tied together. Gray mapping, a Hamming code and a diagonal interleaver turn the typical error, a neighbouring bin, into single bit errors that the code corrects. With a constant envelope and a very simple receiver, CSS is the modulation behind LoRa, one of the most widely used radios of the Internet of Things.
