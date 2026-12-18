# Experiment 34: Frequency-Hopping Spread Spectrum

!!! info "From the book"
    Part IX, Spread Spectrum: CDMA and Frequency Hopping. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To build a frequency-hopping spread spectrum (FHSS) link in which the transmitter jumps between 16 channels in a pseudo-random pattern set by a key, and to see how hopping protects the link: a narrowband interferer destroys only the hops that land on its channel, several users with different keys share the band with only occasional collisions, and a receiver without the right key cannot follow the link. The same link is then run over the air between the Deep Radio<sup>®</sup> Transmitter and Receiver.

## What you will learn

-   How frequency hopping spreads a narrowband signal over a wide band, and what the hop set, the dwell time and the hop pattern are

-   Why a narrowband interferer costs a hopping link only the share of hops it hits, *J*/*N*, while it blocks a fixed-channel link completely

-   How users with different keys share the band (frequency-hopping multiple access), and how often they collide

-   How a polyphase FFT channelizer splits a wide band into channels

-   Why the hop key is a shared secret for synchronisation but not encryption

**Hardware:** none for Part A; the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver, with antennas or a cable and a 30–40 dB attenuator, for Part B; a second transmitter (another Deep Radio<sup>®</sup> set) for the shared-band step, if available. **Software:** YESDR Studio with the flowgraphs `FHSS_SIM.grc`, `FHSS_TX.grc` and `FHSS_RX.grc`. [Experiment 33](exp33-direct-sequence-cdma-many-users-on-one-channel.md) (direct-sequence CDMA) is the companion: it spreads with a code instead of hops. Use only 865–867 MHz and a low transmitter gain over the air.

## The flowgraphs

Two Embedded Python blocks carry the link: **FHSS Transmitter** and **FHSS Receiver**. Both contain the same few functions (frame, hop pattern, CRC, channelizer), so the code can be read and changed in one place.

**Table 34.2: Flowgraphs of this experiment**

| **Flowgraph**  | **What it does**         | **Signal path**                                                                                                                                                                         |
|:---------------|:-------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `FHSS_SIM.grc` | The whole link, no radio | FHSS Transmitter (key, message) + second user (key 777) + tone interferer + Noise Source → Throttle (500 kS/s) → FHSS Receiver                                                          |
| `FHSS_TX.grc`  | Transmitter              | FHSS Transmitter (500 kS/s) → Rational Resampler (×4: 2 MS/s) → Rotator (band centred **tone_off** above the centre frequency) → Deep Radio<sup>®</sup> Sink                                |
| `FHSS_RX.grc`  | Receiver                 | Deep Radio<sup>®</sup> Source (1.92 MS/s) → Frequency Xlating FIR Filter (shift by tone_off + coarse correction, ÷4: 480 kS/s) → Rational Resampler (25/24: 500 kS/s) → AGC → FHSS Receiver |

**Table 34.3: Controls and displays**

| **Control or display**                            | **Meaning**                                                                                                                                             |
|:--------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------|
| Message                                           | Text to send, in 4-byte chunks, repeated every 256 hops (5.12 s)                                                                                        |
| Hop key of the transmitter / of the receiver      | The key of Equation (34.3); the link works only when the two are equal                                                                                  |
| Hopping, Channel when hopping is off              | Off: every frame on one channel, for comparison                                                                                                         |
| Receiver: Follow the hop key / Accept any channel | Follow: accept a frame only on the channel the key predicts. Any channel: accept every frame with a good CRC                                            |
| Second user, Narrowband interferer (simulation)   | A second transmitter with key 777 and its own message; a tone in the middle of one channel, set in dB relative to the signal                            |
| Waterfall                                         | The 500 kHz band: each short line is one hop                                                                                                            |
| Channel of each frame                             | Blue: frames accepted; red: frames found but not accepted (other key or CRC error), drawn 0.3 s late                                                    |
| Received message, Receiver                        | The message rebuilt from the accepted chunks (···· for a missing chunk) and the counts: hops accepted, lost, CRC errors, rejected, accepted per channel |

![Hopping over the band](images/exp34-fig1.webp)

*Figure 34.1: (a) Spectrogram of the 500 kHz band: short 2-FSK bursts hopping over the 16 channels, and a narrowband interferer on channel 5; (b) the hop patterns given by two keys*

![The window of FHSS_SIM](images/exp34-fig2.webp)

*Figure 34.3: The window of FHSS_SIM with the interferer on channel 5 and the second user on: the band, the channel of each frame (accepted in blue, rejected in red), the message and the counts*

## Procedure

### Part A: The link in simulation (`FHSS_SIM.grc`)

1.  Run `FHSS_SIM.grc`. The waterfall shows short bursts all over the band; the message appears within a few seconds, and the counts show almost no lost hops.

2.  **Interferer.** Switch the narrowband interferer on, on channel 5, at +10 dB. Note the hops lost and the accepted count of channel 5. Raise the interferer to +30 dB: the loss stays about the same. Compare with Equation (34.4).

3.  **No hopping.** Set **Hopping** to Off on channel 5 and the receiver to **Accept any channel**. The message stops. Move the fixed channel to 6: it comes back. Set hopping on again and the receiver to follow the key.

4.  **A second user.** Switch on the second user (key 777). Its frames appear as red marks: decoded, but rejected. Note the extra lost hops (collisions) and compare with Equation (34.5).

5.  **The key.** Change the hop key of the receiver to another number. Count the accepted hops for a minute and look at the message: which parts get through, and why?

6.  **Noise.** Lower the SNR in steps of 2 dB and note where hops begin to be lost.

### Part B: Frequency hopping over the air (`FHSS_TX.grc` and `FHSS_RX.grc`)

1.  Run `FHSS_TX.grc` at 866 MHz with the band centred 300 kHz above (tone_off = 300 kHz) and a message of your own. The transmitted spectrum jumps across 400 kHz.

2.  Run `FHSS_RX.grc` with the same centre frequency, tone_off and key, and the frequency offset of the radios ([Experiment 17](exp17-carrier-recovery-with-the-pll-and-the-costas-loop.md), Part C) as the coarse correction. The message appears.

3.  Set the coarse correction to 0 and compare the lost hops: the 2-FSK tones move with the offset towards the edge of their channel filter.

4.  Change the key at one end only, then the other way round.

5.  If a second transmitter is available, run `FHSS_TX.grc` on it with another key and message, in the same band. Watch the red marks and the collisions.

**Table 34.4: Your measurements**

| **Measurement**                                       | **Setting**     | **Your value** | **Expected**           |
|:------------------------------------------------------|:----------------|:---------------|:-----------------------|
| Hops received, interferer on 1 channel                | +10 dB / +30 dB |                | 94 % (Equation 34.4)   |
| Hops received, no hopping, interferer on that channel | +10 dB          |                | 0 %                    |
| Hops received with one other user                     | key 777         |                | 94 % (Equation 34.5)   |
| Frames accepted with a wrong key                      | per 256 hops    |                | about 16               |
| SNR at which half of the hops are lost                | simulation      |                | about −8 dB in 500 kHz |
| Hops lost over the air                                | Part B          |                |                        |

## Conclusion

Frequency hopping spreads a narrowband link over a wide band by moving it, not by widening it. A narrowband interferer then costs the link only the share of hops it hits, *J*/*N*, where it would block a fixed channel completely, and several users with different keys share the band with collisions that grow slowly as users are added. The key gives the transmitter and the receiver the same pseudo-random pattern; it is a means of synchronisation and separation, not of secrecy. A wideband receiver built on a polyphase channelizer watches all the channels at once and shows the hops of every user in the band.
