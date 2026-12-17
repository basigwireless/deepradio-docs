# Experiment 28: Real-Time Audio Streaming over OFDM

!!! info "From the book"
    Part VII, Multicarrier Communications: OFDM and OTFS. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To send sound, from a test tone, a microphone or a sound file, over the OFDM packet link of [Experiment 26](exp26-live-video-streaming-over-ofdm.md), at four qualities from 8 kHz ADPCM to 48 kHz uncompressed PCM, and to play it at the receiver without gaps, while packets arrive in bursts and some are lost.

## What you will learn

-   How the sampling rate and the number of bits per sample set the bandwidth and the bit rate of digital sound

-   How IMA ADPCM codes sound with 4 bits per sample by predicting each sample and coding only the error, with a step size that adapts to the sound

-   Why every packet should decode by itself, and what this costs

-   What a jitter buffer does, and how much delay it adds

-   How a receiver hides a lost packet, and why two sound cards never run at exactly the same speed

**Hardware:** the Deep Radio<sup>®</sup> Transmitter (HackRF) and Receiver (RTL-SDR) with antennas at 865–867 MHz at low power, or a cable with a 30–40 dB attenuator; a microphone on the transmitting PC and a loudspeaker or headphones on the receiving PC. **Software:** YESDR Studio with the Deep Radio<sup>®</sup> blocks, alsa-utils (`arecord` and `aplay`) on both PCs, FFmpeg on the transmitting PC for sound files other than 16-bit WAV, and the flowgraphs `AUDIO_TX.grc` and `AUDIO_RX.grc`. The OFDM packet is that of [Experiment 26](exp26-live-video-streaming-over-ofdm.md) (220 bytes, one slot every 1 ms); do [Experiment 26](exp26-live-video-streaming-over-ofdm.md) first.

## The flowgraphs

### Transmitter: AUDIO_TX

The **OFDM Sound Sender**, an Embedded Python block, starts a sound thread when the flowgraph starts. The thread reads the source typed in the **Sound** box (Table 28.2): a test tone, the microphone through `arecord`, or a sound file, which it decodes once (directly for 16-bit WAV, with FFmpeg for anything else), resamples to the chosen quality and plays at the speed of the clock, looped. Every *n* samples (Table 28.1) it builds one packet, codes it as an OFDM packet and puts it in a queue. The `work` function gives each 1 ms slot to the next packet of the queue, or to silence. The status line shows the source, the quality, packets per second and the share of the link, the level and the peak (with a warning when the sound is too loud). The **Volume** slider scales the sound.

```python
pcm = mic.read()                                     # or the next n samples of the file
x = pcm.astype(np.float64) * self._volume
pcm = np.clip(np.round(x), -32768, 32767).astype(np.int16)
raw = L.audio_packet_bytes(self.seq, mode, pcm, self.state)   # 'A', seq, mode, state, sound, CRC
self.seq = (self.seq + 1) & 0xFFFF
with self._lock:
    self._q.append(L.audio_burst(raw))               # one OFDM packet, one 1 ms slot
```

**Table 28.2: What to type in the Sound box (then press Enter)**

| **Type**                  | **Source**                                                                                       |
|:--------------------------|:-------------------------------------------------------------------------------------------------|
| `tone` or `tone:440`      | Test tone of 1 kHz (or the frequency given), 1 s on and 0.5 s off, so that gaps are easy to hear |
| `mic` or `mic:hw:1,0`     | The microphone (the default sound input, or that ALSA device), read with `arecord`               |
| `/home/student/music.mp3` | Sound file: .wav, .mp3, .ogg, .flac, .m4a, or the sound of a video; looped                       |
| (empty)                   | Nothing is sent                                                                                  |

### Receiver: AUDIO_RX

The front end is that of [Experiment 26](exp26-live-video-streaming-over-ofdm.md): the **Deep Radio<sup>®</sup> Source** (RTL-SDR, 1.92 MS/s), a **DC Blocker**, a **Multiply** by a tone at −(Coarse frequency correction), a **Rational Resampler** 25/24 to 2 MS/s and an **Add** of noise of adjustable amplitude. The **OFDM Sound Receiver** finds and decodes the packets exactly as the video receiver does, decodes the sound of each good packet and puts it into the jitter buffer, which a thread empties into `aplay` at the speed of the clock. The constellation, \|*H*(*k*)\| and the spectrum are shown as in [Experiment 26](exp26-live-video-streaming-over-ofdm.md). The **Received** box shows the quality, packets per second, the share of lost packets (filled in), the buffer, good packets and CRC errors, the frequency offset and the SNR. With **Record received sound** On, the sound of every good packet is written to `received_sound_<date>_<time>.wav`.

**Table 28.3: Flowgraphs and controls**

| **Flowgraph or control**                                                | **What it does**                                                                                        |
|:------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------|
| `AUDIO_TX.grc`                                                          | OFDM Sound Sender, Deep Radio<sup>®</sup> Sink (HackRF), transmitted spectrum                                       |
| Sound                                                                   | Test tone, microphone or sound file (Table 28.2); press Enter                                           |
| Sound quality                                                           | 8, 16 or 32 kHz ADPCM, or 48 kHz PCM (Table 28.1)                                                       |
| Volume                                                                  | 0–4; keep the peak below 100 %                                                                          |
| Transmit                                                                | On, or Off to pause                                                                                     |
| `AUDIO_RX.grc`                                                          | RTL-SDR front end of [Experiment 26](exp26-live-video-streaming-over-ofdm.md), OFDM Sound Receiver, constellation, \|*H*(*k*)\|, received spectrum |
| Coarse frequency correction, Detection threshold, Added noise amplitude | As in [Experiment 26](exp26-live-video-streaming-over-ofdm.md)                                                                                     |
| Speaker                                                                 | On, or Off                                                                                              |
| Record received sound                                                   | Off, or On: save the received sound to a .wav file                                                      |

### Installing the sound tools

Both PCs need alsa-utils for the sound card, and the transmitter needs FFmpeg for sound files other than 16-bit WAV:

```bash
$ sudo apt install alsa-utils ffmpeg
$ arecord -l          # list the microphones (card and device numbers)
$ aplay -l            # list the loudspeakers
```

## Procedure

### Part A: A test tone

1.  Connect the radios with a cable and an attenuator, or place the antennas 2–3 m apart. Run `AUDIO_TX.grc` and `AUDIO_RX.grc` at 866 MHz. The transmitter starts with the test tone at 16 kHz ADPCM.

2.  Set the **Coarse frequency correction** of the receiver as in [Experiment 26](exp26-live-video-streaming-over-ofdm.md). You should hear the tone, 1 s on and 0.5 s off, with no clicks. Note the packets per second and the buffer from the status lines.

### Part B: Quality

1.  Type the path of a music file in the **Sound** box. Listen at each **Sound quality**. Describe the difference between 8, 16 and 32 kHz. Can you hear a difference between 32 kHz ADPCM and 48 kHz PCM?

2.  Note the packets per second and the share of the link for each quality in Table 28.4 and compare them with Table 27.1.

### Part C: Microphone

1.  Type `mic` and speak. Set the **Volume** so that the peak stays below 100 %. Use headphones at the receiver, or keep the two PCs apart, so that the sound does not go round the loop.

2.  Clap your hands and estimate the delay between the clap and the sound from the receiver.

### Part D: Lost packets

1.  Raise the **Added noise amplitude** of the receiver step by step. Note the SNR and the share of lost packets at which you first hear the filled-in gaps, and where the sound breaks up.

2.  Repeat at 48 kHz PCM. Is the sound more or less robust than 16 kHz ADPCM at the same SNR? Why (packets per second, Equation 28.2)?

3.  Switch **Record received sound** on for 20 s, then open the .wav file in Audacity and find a filled-in gap.

**Table 28.4: Your observations**

| **Quality**  | **Packets/s** | **Share of the link** | **Sound** | **SNR at first gaps** |
|:-------------|:--------------|:----------------------|:----------|:----------------------|
| 8 kHz ADPCM  |               |                       |           |                       |
| 16 kHz ADPCM |               |                       |           |                       |
| 32 kHz ADPCM |               |                       |           |                       |
| 48 kHz PCM   |               |                       |           |                       |

## Conclusion

Sound needs little of a digital link: 64 kbit/s of ADPCM, 4 % of the OFDM link, gives clear wideband speech, and even uncompressed 48 kHz PCM uses less than half of it. Every packet carries its own coder state, so a lost packet costs only its own few milliseconds, and the receiver fills it in. A jitter buffer turns packets that arrive in bursts into a steady stream for the sound card, at the cost of about 150 ms of delay, and it must also absorb the small difference between the clocks of two sound cards.
