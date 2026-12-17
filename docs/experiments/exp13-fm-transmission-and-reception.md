# Experiment 13: FM Transmission and Reception

!!! info "From the book"
    Part V, Analog Communications. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To receive and demodulate commercial FM broadcast stations, to study the spectrum of the captured band before and after decimation and the demodulated broadcast signal, and to build a complete FM link by transmitting an audio signal and receiving it, using the FM_TX and FM_RX flowgraphs in YESDR Studio.

**Hardware:** Deep Radio<sup>®</sup> Receiver (Parts A and B) and Deep Radio<sup>®</sup> Transmitter (Part B). **Software:** YESDR Studio.

## What you will learn

-   How frequency modulation works, and how Carson’s rule predicts the bandwidth of an FM signal

-   What a broadcast FM station transmits: the mono audio, the stereo pilot, the stereo difference signal and RDS

-   How a receiver selects one station, why it decimates, and what the spectrum looks like before and after

-   How FM is demodulated digitally with a phase discriminator, and why pre-emphasis and de-emphasis are used

-   How a digital FM modulator works, and how the sample rate changes along a transmitter and a receiver

## The flowgraphs

Two flowgraphs are used. They are in the `flowgraphs` folder of the course files as `FM_TX.grc` (Deep Radio<sup>®</sup> Transmitter) and `FM_RX.grc` (Deep Radio<sup>®</sup> Receiver). Both carry the YESDR Studio banner. Both radios are tuned 250 kHz below the FM carrier and the signal is shifted by 250 kHz in software, so that the DC spike of the receiver and the carrier leakage of the transmitter fall outside the FM channel. The frequency controls of both flowgraphs therefore give the frequency of the FM carrier itself.

### Transmitter: FM_TX

**Step 1 – Audio Source.** This Embedded Python block makes the message at 48 kS/s: a single tone (to check Carson’s rule), two tones, or a WAV file. A WAV file may have any sample rate and may be stereo: the block mixes it to mono, resamples it to 48 kHz and normalises it to a peak of 1, so it always plays at the right speed and pitch. If the file cannot be read, the block sends a tone and prints the reason in the terminal.

**Step 2 – Audio filter and level (Low Pass Filter, Multiply Const).** The audio is limited to 15 kHz and multiplied by the **Audio level**. Since a message sample of 1 gives the full deviation, the level sets the deviation actually reached: with the default level of 0.7 and a peak deviation of 75 kHz, a tone swings the frequency by 0.7 × 75 = 52.5 kHz.

**Step 3 – Pre-emphasis (FM Preemphasis).** Equation (13.9) with τ = 50 µs. High audio frequencies are boosted, so tones above about 3 kHz reach a larger deviation than their level suggests.

**Step 4 – FM modulation (Rational Resampler, Frequency Mod).** The audio is interpolated by 8 to 384 kS/s and frequency-modulated with sensitivity *k* = 2π × **Peak frequency deviation**/384 000 (Equation 13.8). At 384 kS/s even the 75 kHz deviation turns the phase by at most 1.23 rad per sample.

**Step 5 – To the radio (Rational Resampler, Signal Source, Multiply, Deep Radio<sup>®</sup> Sink).** The resampler raises the rate by 125/24 to 2 MS/s, the Multiply by a 250 kHz complex tone shifts the signal up by 250 kHz, and the Deep Radio<sup>®</sup> Sink, tuned to the carrier frequency minus 250 kHz, transmits it. A QT GUI Time Sink shows 20 ms of the message, and a QT GUI Frequency Sink shows the transmitted spectrum, with the FM carrier 250 kHz to the right of centre.

**FM transmitter blocks and rates**

| **Block**               | **Settings**                     | **What it does**                  | **Rate** |
|:------------------------|:---------------------------------|:----------------------------------|:---------|
| Audio Source            | Tone, two tones or WAV file      | Makes the message                 | 48 kS/s  |
| Low Pass Filter         | Cut-off 15 kHz, transition 2 kHz | Limits the audio bandwidth        | 48 kS/s  |
| Multiply Const          | Audio level                      | Sets the deviation reached        | 48 kS/s  |
| FM Preemphasis          | τ = 50 µs                        | Boosts the high audio frequencies | 48 kS/s  |
| Rational Resampler      | Interpolation 8                  | Raises the rate for the modulator | 384 kS/s |
| Frequency Mod           | Sensitivity 2πΔ*f*/384 000       | FM modulation, Equation (13.8)    | 384 kS/s |
| Rational Resampler      | Interpolation 125, decimation 24 | Raises the rate to the SDR rate   | 2 MS/s   |
| Signal Source, Multiply | 250 kHz, complex                 | Shifts the signal 250 kHz up      | 2 MS/s   |
| Deep Radio<sup>®</sup> Sink         | Carrier − 250 kHz, TX VGA gain   | Transmits the signal              | 2 MS/s   |

### Receiver: FM_RX

**Step 1 – Capture (Deep Radio<sup>®</sup> Source).** The Deep Radio<sup>®</sup> Receiver is tuned 250 kHz below the station and delivers complex samples at 1.92 MS/s, covering ±0.96 MHz. The first Frequency Sink shows this whole captured band: the wanted station 250 kHz right of centre, the neighbouring stations, and the receiver’s DC spike at the centre, away from the station.

**Step 2 – Channel selection and decimation (Frequency Xlating FIR Filter).** The filter shifts the station (plus the Frequency offset correction) to 0 Hz, keeps ±100 kHz with a 20 kHz transition, and decimates by 8, so the rest of the receiver runs at 240 kS/s. By Carson’s rule (Equation 13.3) a mono broadcast signal needs about 180 kHz, so the ±100 kHz pass band keeps the whole signal, and the neighbouring stations, 200 kHz away, are removed before they can alias. The second Frequency Sink shows the station after filtering and decimation.

**Step 3 – FM demodulation (Quadrature Demod).** The block computes the phase change between successive samples (Equation 13.5) and scales it by 240 000/(2π × 75 000), so a deviation of 75 kHz gives an output of 1. Its output is the multiplex signal of Figure 13.1, shown on the third Frequency Sink from 0 to 120 kHz.

**Step 4 – De-emphasis (FM Deemphasis).** Equation (13.4) with τ = 50 µs, matching Indian broadcast stations and the FM_TX transmitter.

**Step 5 – Audio filter and decimation (Low Pass Filter).** A 15 kHz low-pass filter keeps the mono (L + R) audio and removes the pilot, the stereo signal and RDS, and the rate is divided by 5 to 48 kS/s.

**Step 6 – Playback and recording (Multiply Const, Audio Sink, Audio Recorder).** The audio is scaled by the **Volume** and played at 48 kHz. While **Record audio to WAV** is ticked, the Audio Recorder (an Embedded Python block) writes the audio to a 16-bit WAV file; each recording gets a new file named after the date and time. A Time Sink and a Frequency Sink show the recovered audio.

**Step 7 – Tuning error (Moving Average, Keep 1 in N, Number Sink).** The discriminator output is averaged over 0.1 s and multiplied by 75, giving the offset of the carrier from the tuned frequency in kilohertz. When receiving your own transmitter, add this reading to the Frequency offset correction until it is close to 0.

**FM receiver blocks and rates**

| **Block**                    | **Settings**                                 | **What it does**                     | **Rate**  |
|:-----------------------------|:---------------------------------------------|:-------------------------------------|:----------|
| Deep Radio<sup>®</sup> Source            | Station − 250 kHz, RX gain                   | Receives the band around the station | 1.92 MS/s |
| Frequency Xlating FIR Filter | Shift 250 kHz, cut-off 100 kHz, decimation 8 | Selects one station                  | 240 kS/s  |
| Quadrature Demod             | Gain 240 000/(2π × 75 000)                   | Phase discriminator                  | 240 kS/s  |
| FM Deemphasis                | τ = 50 µs                                    | Undoes the pre-emphasis              | 240 kS/s  |
| Low Pass Filter              | Cut-off 15 kHz, decimation 5                 | Keeps the mono audio                 | 48 kS/s   |
| Multiply Const               | Volume                                       | Sets the loudness                    | 48 kS/s   |
| Audio Sink, Audio Recorder   | 48 kHz                                       | Plays and records the audio          | 48 kS/s   |

**Controls of the two flowgraphs**

| **Control**                      | **Options / range**               | **Meaning**                                                      |
|:---------------------------------|:----------------------------------|:-----------------------------------------------------------------|
| FM carrier frequency (TX)        | 50 – 1700 MHz (866 MHz)           | Frequency of the transmitted FM carrier.                         |
| Audio source (TX)                | Single tone, two tones, WAV file  | The message.                                                     |
| Tone frequency (TX)              | 100 Hz – 15 kHz (1 kHz)           | Frequency of the test tone; the second tone is 2.5 times higher. |
| WAV file (TX)                    | File name (audio.wav)             | Any rate, mono or stereo; press Enter after typing.              |
| Audio level (TX)                 | 0 – 1 (0.7)                       | Fraction of the peak deviation reached by a full-scale message.  |
| Peak frequency deviation (TX)    | 5, 25, 50, 75 kHz (75 kHz)        | Deviation for a message sample of 1.                             |
| TX VGA gain / RX gain            | 0 – 47 dB (10) / 0 – 49.6 dB (30) | Transmit and receive gain.                                       |
| Station frequency (RX)           | 50 – 1700 MHz (98.3 MHz)          | Frequency of the FM carrier to receive.                          |
| Frequency offset correction (RX) | −50 to +50 kHz (0)                | Tuning correction between the two radios.                        |
| Volume (RX)                      | 0 – 2 (0.5)                       | Loudness of the audio.                                           |
| Record audio to WAV (RX)         | on / off                          | Records the audio while ticked.                                  |
| Recording file name (RX)         | File name (fm_audio.wav)          | Date and time are added to each recording.                       |

**Transmitting legally.** Never transmit in the 88–108 MHz broadcast band over the air: it interferes with licensed stations, and the receiver may pick up a broadcast station instead of your own signal. The 865–867 MHz band is licence-exempt in India for low-power short-range devices; an FM signal with 75 kHz deviation occupies about ±90 kHz around its carrier, so over the air keep the transmitter’s carrier between 865.2 and 866.8 MHz. Keep the transmit gain low, or connect the two radios by a cable with a 30–40 dB attenuator. The receiver may be tuned anywhere in its range.

## Procedure

### Part A: Receiving a broadcast FM station

1.  Open `FM_RX.grc` on the Deep Radio<sup>®</sup> Receiver and run it. Set the **Station frequency** to a strong local FM station, for example 98.3 MHz or 93.5 MHz. Adjust the **RX gain** until the station stands well above the noise without overloading the receiver (the noise floor should not rise when the gain is increased further).

2.  **The captured band.** On the first Frequency Sink, identify the wanted station 250 kHz right of centre, the neighbouring stations 200 kHz apart, and the DC spike at the centre. Note how many stations fit in the 1.92 MHz band.

3.  **After decimation.** On the second Frequency Sink, the station is centred at its own frequency and only ±120 kHz is shown. Check that the neighbouring stations have gone. Measure the width of the station where its spectrum falls 20 dB below its top, and compare it with Carson’s rule (Equation 13.3) for mono and for stereo.

4.  **The multiplex signal.** On the third Frequency Sink, identify the L + R audio below 15 kHz, the 19 kHz pilot, the L − R band from 23 to 53 kHz and, if the station sends it, RDS around 57 kHz (Figure 13.1). Is the station in stereo?

5.  **The audio.** Listen to the station and set the **Volume**. Compare the audio spectrum with the multiplex signal: what has the 15 kHz filter removed?

6.  **Recording.** Tick **Record audio to WAV** for about 10 s and untick it. Play the file (its name is printed in the terminal) and check that it sounds the same.

7.  **Tuning error.** Move the **Frequency offset correction** to +20 kHz and to +60 kHz and listen. Read the carrier offset in the Readings box, and explain why the audio distorts when the station is no longer inside the ±100 kHz channel filter.

### Part B: An FM link with your own transmitter

1.  Open `FM_TX.grc` on the Deep Radio<sup>®</sup> Transmitter. Leave the FM carrier at 866 MHz, the audio source at Single tone (1 kHz), the audio level at 0.7 and the peak deviation at 75 kHz. Use a low TX VGA gain, or a cable and attenuator.

2.  Set the receiver’s **Station frequency** to 866 MHz and run both flowgraphs. You should hear the 1 kHz tone.

3.  **Frequency alignment.** Read the carrier offset in the Readings box and add it to the **Frequency offset correction** until the reading is within about ±1 kHz.

4.  **Carson’s rule.** For each combination in Table 13.1, measure the bandwidth of the received signal on the second Frequency Sink, at 20 dB below its top, and compare it with Equation (13.3). Use tone frequencies below 2 kHz, where pre-emphasis changes the deviation little; for higher tones, explain why the measured bandwidth is larger than Carson’s rule with the nominal deviation.

5.  **Deviation and loudness.** With the tone at 1 kHz, change the audio level to 0.3 and to 1.0, and the peak deviation to 25 kHz. Observe how the bandwidth and the loudness change, and explain why a smaller deviation makes the audio quieter.

6.  **The multiplex of your own signal.** Compare the third Frequency Sink with that of the broadcast station. Why does your transmitter show no 19 kHz pilot?

7.  **Music or speech.** Copy a WAV file to the transmitter, type its name in the **WAV file** box (press Enter) and select **WAV file** as the audio source. Listen at the receiver and record a few seconds.

8.  **Narrowband FM.** Set the peak deviation to 5 kHz. Measure the bandwidth and listen. What would have to change in the receiver to make the audio as loud as with 75 kHz?

**Table 13.1: Bandwidth of the FM signal with a single tone**

| **Peak deviation setting** | **Audio level** | **Tone (kHz)** | **Measured bandwidth (kHz)** | **Carson, Eq. (13.3) (kHz)** |
|:---------------------------|:----------------|:---------------|:-----------------------------|:-----------------------------|
| 75 kHz                     | 0.7             | 1              |                              | 107                          |
| 75 kHz                     | 0.7             | 2              |                              |                              |
| 75 kHz                     | 0.3             | 1              |                              |                              |
| 75 kHz                     | 1.0             | 1              |                              |                              |
| 25 kHz                     | 0.7             | 1              |                              |                              |
| 5 kHz                      | 0.7             | 1              |                              |                              |

## Conclusion

A broadcast FM receiver was built from a channel filter with decimation, a phase discriminator, de-emphasis and an audio filter, and the spectrum at each stage showed what each block does: the captured band holds many stations, decimation keeps one, and the demodulated multiplex signal holds the mono audio, the stereo pilot, the stereo difference signal and RDS. The matching transmitter, with pre-emphasis and a digital FM modulator, completed an FM link, and its bandwidth followed Carson’s rule.
