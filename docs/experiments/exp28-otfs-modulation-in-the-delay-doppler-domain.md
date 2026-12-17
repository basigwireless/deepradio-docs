# Experiment 28: OTFS: Modulation in the Delay–Doppler Domain

!!! info "From the book"
    Part VII, Multicarrier Communications: OFDM and OTFS. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To transmit coded data with OTFS (orthogonal time frequency space modulation), which places the symbols on a delay-Doppler grid instead of on subcarriers and time slots, over the same radios, preamble and channel codes as the OFDM link of [Experiment 48](exp48-deep-learning-ofdm-receiver.md). The experiment then compares OTFS with OFDM in noise, in a static multipath channel and in a multipath channel with Doppler.

## What you will learn

-   The delay-Doppler description of a wireless channel, and why it changes slowly even when the channel at each frequency and time changes fast

-   How OTFS is built on top of OFDM: the inverse symplectic FFT (ISFFT) before the OFDM modulator and the SFFT after the demodulator

-   Why every OTFS symbol sees the whole bandwidth and the whole frame (full diversity), while an OFDM symbol sees one subcarrier

-   How a single pilot in the delay-Doppler grid measures the time variation of the channel

-   Where a simple OTFS receiver reaches its limits

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and Receiver, over the air at 865–867 MHz at low power or through a cable with a 30–40 dB attenuator. **Software:** YESDR Studio with `OTFS_TX_coded.grc` and `OTFS_RX_coded.grc`; [Experiment 21](exp21-forward-error-correction-convolutional-turbo-polar-and-ldpc-codes.md) (channel codes) and Experiments [23](exp24-ofdm-fundamentals-subcarriers-ifft-and-cyclic-prefix.md), [24](exp25-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md) and [47](exp48-deep-learning-ofdm-receiver.md) (OFDM) first.

## The flowgraphs

**Table 28.2: Flowgraphs and blocks**

| **Flowgraph**       | **Blocks**                                                                                                                                                                                                                                                                                                                                                                                                             |
|:--------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `OTFS_TX_coded.grc` | 1 payload builder (text or PRBS, CRC-16) → 2 channel encoder → 3 interleaver and scrambler → 4 mapper → 5 OTFS modulator (delay-Doppler grid, pilot, ISFFT, OFDM with CP, preamble) → 6 frame player (once per SEND or every 1 ms) → Deep Radio<sup>®</sup> Transmitter                                                                                                                                                                            |
| `OTFS_RX_coded.grc` | Deep Radio<sup>®</sup> Receiver 1.92 MS/s → DC blocker, coarse frequency correction, ×25/24 → 1 frame detector → 2 synchronisation and Wigner transform (offset, *H*, noise, FFT) → 3 MMSE equaliser and SFFT → 4 delay-Doppler pilot tracking → 5 soft demapper → 6 descrambler and deinterleaver → 7 decoder → 8 CRC and text → 9 BER and FER. Displays: delay-Doppler constellation, delay profile \|*h*(τ)\|, Doppler profile of the pilot |

## Procedure

1.  Run `OTFS_TX_coded.grc` (866 MHz, low gain, QPSK, uncoded, **Continuous**) and `OTFS_RX_coded.grc` with the same settings and the coarse frequency correction of your Deep Radio<sup>®</sup> Receiver (as in [Experiment 48](exp48-deep-learning-ofdm-receiver.md)). The text should appear with CRC OK.

2.  Look at the delay profile: how many paths can you see, and how far apart are they? Look at the Doppler profile of the pilot: is it one bin wide? Note the residual Doppler in the status line.

3.  Set **Payload** = PRBS on both sides and **BER reference** to match. Raise **Added noise amplitude** step by step and note BER and FER for uncoded, convolutional 1/2 and LDPC 1/2.

4.  Repeat with the OFDM link of [Experiment 48](exp48-deep-learning-ofdm-receiver.md) at the same positions and gains, and compare (Table 28.3).

5.  Move the receiving antenna slowly by hand during reception. What happens to the Doppler profile of the pilot, and to the FER of OTFS and OFDM?

**Table 28.3: Your results (FER at the same added noise)**

| **Coding**        | **OTFS** | **OFDM** |
|:------------------|:---------|:---------|
| Uncoded           |          |          |
| Convolutional 1/2 |          |          |
| LDPC 1/2          |          |          |

## Conclusion

OTFS reuses the whole OFDM chain and adds only an ISFFT at the transmitter and an SFFT at the receiver. In exchange, every symbol experiences the whole bandwidth and the whole frame. In simulation over three static paths, this turned the slow, fading-limited BER curve of OFDM into a steep one, error-free from 24 dB uncoded and from 12 dB with a rate-1/2 convolutional code. With paths of different Doppler, OTFS with its single delay-Doppler pilot still beat OFDM by a large margin, but the simple time-frequency equaliser left an error floor that a delay-Doppler equaliser would remove.
