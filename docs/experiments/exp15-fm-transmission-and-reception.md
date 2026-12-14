# Experiment 15: FM Transmission and Reception

## Aim

To frequency-modulate an audio file in Deep Radio<sup>®</sup> Forge and transmit it with the Deep Radio<sup>®</sup> Transmitter, and to receive and demodulate it both with GQRX and with a Deep Radio<sup>®</sup> Forge receiver using the Deep Radio<sup>®</sup> Receiver.

**Hardware:** Deep Radio<sup>®</sup> Transmitter and Deep Radio<sup>®</sup> Receiver. **Software:** Deep Radio<sup>®</sup> Forge, GQRX.

## Procedure

### Part A: FM transmission

1.  Open **Files** and go to the Documents-CRL folder.

2.  Open `FM_Tx.grc` with Deep Radio<sup>®</sup> Forge (Figure 15.1).

3.  Double-click the **Wav File Source** block, select the audio file to transmit and set **Repeat** as required (Figure 15.2). Use a mono WAV file sampled at 48 kHz; see the notes below.

4.  Double-click the **Deep Radio<sup>®</sup> Sink** block and set the **Center Freq** to the frequency you will use (98.3 MHz in the saved flowgraph) and a low transmit gain. Read the note on choosing the frequency first.

5.  Run the flowgraph. The QT GUI Sink shows the spectrum, waterfall, time signal and constellation of the transmitted signal.

<figure markdown>
![FM transmitter flowgraph (FM_Tx.grc)](images/exp15-fig1.webp)
<figcaption>Figure 15.1: FM transmitter flowgraph (FM_Tx.grc)</figcaption>
</figure>

<figure markdown>
![Wav File Source properties](images/exp15-fig2.webp)
<figcaption>Figure 15.2: Wav File Source properties</figcaption>
</figure>

**FM transmitter blocks (with a 48 kHz WAV file)**

| **Block**          | **Settings**                                             | **What it does**                                          | **Actual rate** |
|:-------------------|:---------------------------------------------------------|:----------------------------------------------------------|:----------------|
| Wav File Source    | File, Repeat: Yes                                        | Reads the audio samples                                   | kS/s            |
| Multiply Const     | 0.7                                                      | Scales the audio, which sets how far the frequency swings | kS/s            |
| Low Pass Filter    | Decimation 6, sample rate 50k, cut-off 20 kHz            | Limits the audio bandwidth and divides the rate by 6      | kS/s            |
| WBFM Transmit      | Audio 48k, quadrature 96k, τ 75 µs, max deviation 50 kHz | Pre-emphasis and FM modulation; doubles the rate          | kS/s            |
| Rational Resampler | Interpolation 10000, decimation 20                       | Raises the rate by 500 to the SDR rate                    | MS/s            |
| Deep Radio<sup>®</sup> Sink    | 8 MS/s, 98.3 MHz                                         | Transmits the signal                                      | MS/s            |
| QT GUI Sink        | Bandwidth 8 MHz                                          | Displays the transmitted signal                           | MS/s            |

### Part B: FM reception with GQRX

1.  Open **GQRX** ([Experiment 4](exp04-spectrum-analysis-using-gqrx.md)).

2.  In **Receiver Options**, tune to the transmitting frequency.

3.  Set **Mode** to **WFM** and adjust the gain (Figure 15.3).

<figure markdown>
![GQRX tuned to the FM signal](images/exp15-fig3.webp)
<figcaption>Figure 15.3: GQRX tuned to the FM signal</figcaption>
</figure>

### Part C: FM reception with Deep Radio<sup>®</sup> Forge

1.  Open `FM_RX_WiGuy.grc` with Deep Radio<sup>®</sup> Forge (Figure 15.4).

2.  Double-click the **osmocom Source** block and set **Ch0: Frequency** to the transmitting frequency. (The saved flowgraph uses 700 MHz, so it must be changed to match the transmitter.) Adjust the RF, IF and BB gains if the signal is weak or overloads.

3.  Run the flowgraph. The audio plays through the speakers, the QT GUI Frequency Sink shows the 2 MHz received band, and the QT GUI Sink shows the filtered station.

<figure markdown>
![FM receiver flowgraph (FM_RX_WiGuy.grc)](images/exp15-fig4.webp)
<figcaption>Figure 15.4: FM receiver flowgraph (FM_RX_WiGuy.grc)</figcaption>
</figure>

**FM receiver blocks**

| **Block**          | **Settings**                                                                   | **What it does**                                       | **Rate** |
|:-------------------|:-------------------------------------------------------------------------------|:-------------------------------------------------------|:---------|
| osmocom Source     | 2 MS/s, RF/IF/BB gain 40/20/20 dB, manual gain, automatic DC and IQ correction | Receives the band around the tuned frequency           | MS/s     |
| Low Pass Filter    | Decimation 8, gain 2, cut-off 100 kHz, transition 10 kHz                       | Keeps one 200 kHz FM channel and divides the rate by 8 | kS/s     |
| WBFM Receive       | Quadrature rate 250k, audio decimation 1                                       | FM demodulation and de-emphasis                        | kS/s     |
| Rational Resampler | Interpolation 24, decimation 250                                               | Converts the audio rate to 24 kS/s                     | kS/s     |
| Audio Sink         | 24 kHz                                                                         | Plays the audio                                        | kS/s     |

## Tasks

1.  **Spectrum.** Observe the transmitted spectrum in GQRX or the QT GUI Frequency Sink and measure its bandwidth. Compare it with Carson’s rule using the deviation and audio bandwidth that the transmitter actually uses (see the notes).

2.  **Modulation level.** Change the Multiply Const value to 0.3 and to 1.0. Observe how the bandwidth and the loudness of the received audio change, and explain why.

3.  **Corrected settings.** Apply the recommended transmitter settings from the notes and compare the bandwidth and audio quality before and after.

4.  **Two receivers.** Compare the audio received with GQRX and with the Deep Radio<sup>®</sup> Forge receiver.

## Description

This experiment builds a complete FM link. In Deep Radio<sup>®</sup> Forge, an audio file is filtered, pre-emphasised, frequency-modulated, resampled to 8 MS/s and transmitted by the Deep Radio<sup>®</sup> Transmitter. The signal is received with the Deep Radio<sup>®</sup> Receiver and demodulated both by GQRX and by a Deep Radio<sup>®</sup> Forge receiver that filters one channel, demodulates it, applies de-emphasis and resamples the audio for the sound card.
