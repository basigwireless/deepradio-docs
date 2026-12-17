# Experiment 14: AM Transmission and Reception

!!! info "From the book"
    Part V, Analog Communications. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To amplitude-modulate an audio signal and transmit it with the Deep Radio<sup>®</sup> Transmitter, and to receive and demodulate it with the Deep Radio<sup>®</sup> Receiver, using the AM_TX and AM_RX flowgraphs in YESDR Studio; to measure the modulation index and the spectrum of AM, and to compare envelope and synchronous detection of AM with and without a carrier.

**Hardware:** Deep Radio<sup>®</sup> Transmitter and Deep Radio<sup>®</sup> Receiver. **Software:** YESDR Studio.

## What you will learn

-   How an AM signal is formed, what its spectrum looks like and how wide it is

-   What the modulation index means, how to measure it, and what happens when it exceeds 100 %

-   How an envelope detector works, and why it needs a carrier

-   How double-sideband suppressed-carrier (DSB-SC) modulation differs from AM, and why it needs a synchronous detector

-   Why AM uses the transmitted power less efficiently than DSB-SC

## The flowgraphs

Two flowgraphs are used. They are in the `flowgraphs` folder of the course files as `AM_TX.grc` (Deep Radio<sup>®</sup> Transmitter) and `AM_RX.grc` (Deep Radio<sup>®</sup> Receiver). Both carry the YESDR Studio banner. As in [Experiment 13](exp13-fm-transmission-and-reception.md), both radios are tuned 250 kHz below the carrier and the signal is shifted by 250 kHz in software, so that the receiver’s DC spike and the transmitter’s carrier leakage fall outside the AM channel. The frequency controls of both flowgraphs give the frequency of the AM carrier itself.

### Transmitter: AM_TX

**Step 1 – Audio Source.** The same Embedded Python block as in FM_TX ([Experiment 13](exp13-fm-transmission-and-reception.md)) makes the message at 48 kS/s: a single tone, two tones, or a WAV file of any sample rate, mixed to mono and normalised to a peak of 1.

**Step 2 – Audio filter (Low Pass Filter).** The audio is limited to the chosen bandwidth *W* (3, 5 or 10 kHz), which sets the bandwidth 2*W* of the AM signal (Equation 14.3).

**Step 3 – Modulation (Multiply Const, Add Const).** The audio is multiplied by the **Modulation index** μ and the carrier term *c* is added: *c* = 1 for AM, *c* = 0 for DSB-SC (Equation 14.1). The result is a real signal, the envelope of the AM signal.

**Step 4 – To the radio (Float To Complex, Rational Resampler, Signal Source, Multiply, Deep Radio<sup>®</sup> Sink).** The envelope becomes the real part of a complex signal, the resampler raises the rate by 125/3 from 48 kS/s to 2 MS/s, and the Multiply by a 250 kHz complex tone of amplitude 0.4 places the carrier 250 kHz above the radio’s tuned frequency; the factor 0.4 keeps the peak of 1 + μ below full scale up to μ = 1.5. The Deep Radio<sup>®</sup> Sink, tuned to the carrier frequency minus 250 kHz, transmits it.

**Step 5 – Displays.** A Time Sink shows 5 ms of the upper and lower envelopes, +(*c* + μ*m*) and −(*c* + μ*m*), the familiar outline of an AM waveform. For μ \> 1 the two envelopes cross. A Frequency Sink shows the AM signal at baseband, with the carrier at 0 Hz and the sidebands on either side.

**AM transmitter blocks and rates**

| **Block**               | **Settings**                    | **What it does**                | **Rate** |
|:------------------------|:--------------------------------|:--------------------------------|:---------|
| Audio Source            | Tone, two tones or WAV file     | Makes the message               | 48 kS/s  |
| Low Pass Filter         | Cut-off *W*, transition 1 kHz   | Limits the audio bandwidth      | 48 kS/s  |
| Multiply Const          | μ                               | Scales the message              | 48 kS/s  |
| Add Const               | *c* = 1 (AM) or 0 (DSB-SC)      | Adds the carrier                | 48 kS/s  |
| Float To Complex        | Imaginary part 0                | Makes a complex baseband signal | 48 kS/s  |
| Rational Resampler      | Interpolation 125, decimation 3 | Raises the rate to the SDR rate | 2 MS/s   |
| Signal Source, Multiply | 250 kHz, amplitude 0.4          | Shifts the signal 250 kHz up    | 2 MS/s   |
| Deep Radio<sup>®</sup> Sink         | Carrier − 250 kHz, TX VGA gain  | Transmits the signal            | 2 MS/s   |

### Receiver: AM_RX

**Step 1 – Capture (Deep Radio<sup>®</sup> Source).** The Deep Radio<sup>®</sup> Receiver is tuned 250 kHz below the station and delivers 1.92 MS/s. The first Frequency Sink shows the captured band, with the station 250 kHz right of centre.

**Step 2 – Channel selection (Frequency Xlating FIR Filter, Low Pass Filter).** The Frequency Xlating FIR Filter shifts the station (plus the Frequency offset correction) to 0 Hz, keeps ±60 kHz and decimates by 8 to 240 kS/s. The Low Pass Filter then keeps the channel, ±3, ±5 or ±10 kHz as chosen, and decimates by 5 to 48 kS/s. The second Frequency Sink shows the channel, with the carrier and both sidebands.

**Step 3 – Automatic gain control (AGC).** A slow AGC, with a time constant of about 1 s, scales the signal so that the carrier stays near 0.5 whatever the RX gain and distance. It is too slow to follow the audio, so it does not change μ.

**Step 4 – Detection (Complex to Mag, or Costas Loop and Complex to Real; Selector).** The **Detector** control selects either the envelope detector \|*z*\| (Equation 14.4) or the synchronous detector: a second-order Costas loop that removes the carrier phase, followed by the real part (Equation 14.5).

**Step 5 – Carrier removal and audio (DC Blocker, Multiply Const, Audio Sink, Audio Recorder).** The DC Blocker removes the carrier, a constant after detection, leaving μ*m*(*t*). The audio is scaled by the **Volume**, played at 48 kHz and, while **Record audio to WAV** is ticked, recorded as in [Experiment 13](exp13-fm-transmission-and-reception.md). A Time Sink shows 10 ms of the envelope \|*z*\|, and a second one 10 ms of the recovered audio.

**Step 6 – Readings (AM Meter).** This Embedded Python block measures, every 0.2 s, the modulation index from the envelope (Equation 14.6), and the carrier offset in hertz. The offset is measured from the phase rotation of *z*^2^, which turns at twice the offset whether or not a carrier is present, so it works for DSB-SC too. Add the offset to the Frequency offset correction until it is within a few tens of hertz.

**AM receiver blocks and rates**

| **Block**                                  | **Settings**                                | **What it does**                     | **Rate**  |
|:-------------------------------------------|:--------------------------------------------|:-------------------------------------|:----------|
| Deep Radio<sup>®</sup> Source                          | Station − 250 kHz, RX gain                  | Receives the band around the station | 1.92 MS/s |
| Frequency Xlating FIR Filter               | Shift 250 kHz, cut-off 60 kHz, decimation 8 | Moves the station to 0 Hz            | 240 kS/s  |
| Low Pass Filter                            | Cut-off ±3, ±5 or ±10 kHz, decimation 5     | Selects the channel                  | 48 kS/s   |
| AGC                                        | Rate 2 × 10^−5^, reference 0.5              | Keeps the carrier level steady       | 48 kS/s   |
| Complex to Mag                             |                                             | Envelope detector                    | 48 kS/s   |
| Costas Loop, Complex to Real               | Order 2, loop bandwidth 0.01                | Synchronous detector                 | 48 kS/s   |
| Selector                                   | Detector control                            | Chooses the detector                 | 48 kS/s   |
| DC Blocker                                 | Length 4096                                 | Removes the carrier                  | 48 kS/s   |
| Multiply Const, Audio Sink, Audio Recorder | Volume, 48 kHz                              | Plays and records the audio          | 48 kS/s   |

**Controls of the two flowgraphs**

| **Control**                      | **Options / range**                          | **Meaning**                                                      |
|:---------------------------------|:---------------------------------------------|:-----------------------------------------------------------------|
| AM carrier frequency (TX)        | 50 – 1700 MHz (866 MHz)                      | Frequency of the transmitted carrier.                            |
| Audio source (TX)                | Single tone, two tones, WAV file             | The message.                                                     |
| Tone frequency (TX)              | 100 Hz – 10 kHz (1 kHz)                      | Frequency of the test tone; the second tone is 2.5 times higher. |
| WAV file (TX)                    | File name (audio.wav)                        | Any rate, mono or stereo; press Enter after typing.              |
| Audio bandwidth W (TX)           | 3, 5, 10 kHz (5 kHz)                         | Audio filter; the AM signal is 2*W* wide.                        |
| Modulation (TX)                  | AM with carrier, suppressed carrier (DSB-SC) | *c* = 1 or 0 in Equation (14.1).                                 |
| Modulation index μ (TX)          | 0 – 1.5 (0.5)                                | Values above 1 over-modulate.                                    |
| TX VGA gain / RX gain            | 0 – 47 dB (10) / 0 – 49.6 dB (30)            | Transmit and receive gain.                                       |
| Station frequency (RX)           | 50 – 1700 MHz (866 MHz)                      | Frequency of the AM carrier to receive.                          |
| Frequency offset correction (RX) | −50 to +50 kHz (0)                           | Tuning correction between the two radios.                        |
| Channel filter (RX)              | ±3, ±5, ±10 kHz (±5 kHz)                     | Half width of the receive filter.                                |
| Detector (RX)                    | Envelope, synchronous (Costas loop)          | How the audio is recovered.                                      |
| Volume (RX)                      | 0 – 4 (1.5)                                  | Loudness of the audio.                                           |
| Record audio to WAV (RX)         | on / off, file name (am_audio.wav)           | Date and time are added to each recording.                       |

**Transmitting legally.** The 865–867 MHz band is licence-exempt in India for low-power short-range devices. The AM signal is only 2*W* wide, so any carrier between 865.1 and 866.9 MHz keeps it inside the band. Keep the transmit gain low, or connect the two radios by a cable with a 30–40 dB attenuator. Never transmit in a broadcast, aviation or other licensed band.

## Procedure

1.  Open `AM_TX.grc` on the Deep Radio<sup>®</sup> Transmitter and `AM_RX.grc` on the Deep Radio<sup>®</sup> Receiver. Leave every control at its default value: a 1 kHz tone, AM with carrier, μ = 0.5, carrier 866 MHz on both, the envelope detector and a ±5 kHz channel filter. Run both flowgraphs; you should hear the tone.

2.  **Frequency alignment.** Read the carrier offset in the Readings box and add it to the **Frequency offset correction** (it is in kHz, the reading in Hz). Repeat until the reading is within about ±50 Hz. On the second Frequency Sink the carrier should now sit at the station frequency.

3.  **Spectrum.** On the transmitter’s baseband Frequency Sink and on the receiver’s channel spectrum, identify the carrier and the two sidebands 1 kHz on either side. Change the tone to 3 kHz and check that the sidebands move with it.

4.  **Modulation index.** For each μ in Table 14.1, read the measured index and the level of one sideband relative to the carrier on the receiver’s channel spectrum, and compare with Equation (14.2), 20 log~10~(μ/2) dB.

5.  **Over-modulation.** Set μ to 1.2. Look at the transmitter’s envelope display and the receiver’s envelope and audio displays, and listen. Note the measured index and the new spectral lines that appear beyond 2*W*. Return μ to 0.5.

6.  **DSB-SC.** Set the modulation to *Suppressed carrier (DSB-SC)* and μ to 0.8. Note what has gone from the spectrum. Listen with the envelope detector: what frequency do you hear? Then select the synchronous detector (the offset must be within about ±300 Hz; correct it first if needed) and listen again.

7.  **Synchronous detection of AM.** Return to AM with carrier. Select the synchronous detector and move the Frequency offset correction 0.5 kHz away from the correct value. What happens to the audio? Repeat with the envelope detector.

8.  **Bandwidth.** Set the audio bandwidth to 10 kHz and select *WAV file* as the audio source (copy a WAV file of speech or music to the transmitter and type its name in the WAV file box). Listen with the channel filter at ±10, ±5 and ±3 kHz, and record a few seconds with each.

**Table 14.1: Modulation index and sideband level (1 kHz tone, AM with carrier)**

| **μ set (TX)** | **μ measured (%)** | **Sideband measured (dB)** | **Sideband, Eq. (14.2) (dB)** | **η, Eq. (14.7) (%)** |
|:---------------|:-------------------|:---------------------------|:------------------------------|:----------------------|
| 0.3            |                    |                            | −16.5                         | 4.3                   |
| 0.5            |                    |                            | −12.0                         | 11.1                  |
| 0.8            |                    |                            | −7.96                         | 24.2                  |
| 1.0            |                    |                            | −6.0                          | 33.3                  |
| 1.2            |                    |                            |                               |                       |

## Conclusion

AM was generated by adding a carrier to the scaled message and was received with a channel filter, an AGC and either an envelope or a synchronous detector. The envelope detector is simple and needs no phase information, but it works only while the carrier keeps the envelope positive (μ ≤ 1). Suppressing the carrier puts all the power into the sidebands, but then a synchronous detector that tracks the carrier phase is needed.
