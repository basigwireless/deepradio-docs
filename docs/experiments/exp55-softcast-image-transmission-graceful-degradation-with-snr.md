# Experiment 55: SoftCast Image Transmission: Graceful Degradation with SNR

!!! info "From the book"
    Part XIV, Semantic Communications. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To send an image over the OFDM link in two ways and compare them as the SNR changes. The digital way sends bits protected by a CRC. The analog, “semantic” way (SoftCast) sends the image’s DCT coefficients directly as amplitudes on the subcarriers, scaled by how much they matter to the picture.

## What you will learn

-   Why digital transmission has a “cliff”: perfect above a threshold SNR, useless below it

-   How the 2-D DCT concentrates the energy of an image in a few coefficients, and how SoftCast scales them to minimise the reconstruction error

-   How a linear (analog) link degrades gracefully: the picture only becomes grainier as the noise grows

-   How the receiver estimates the coefficients with an MMSE estimator, and how PSNR measures image quality

**Hardware:** the Deep Radio<sup>®</sup> Transmitter (HackRF) and Receiver (RTL-SDR); 865–867 MHz at low power or a cable with a 30–40 dB attenuator. **Software:** YESDR Studio with `SEM1_SoftCast_TX.grc` and `SEM1_SoftCast_RX.grc`; the images open in separate windows. Experiments [23](exp23-ofdm-fundamentals-subcarriers-ifft-and-cyclic-prefix.md), [24](exp24-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md) and [47](exp47-deep-learning-ofdm-receiver.md) (OFDM) first.

## The flowgraphs

**Table 55.1: Flowgraphs**

| **Flowgraph**          | **What it does**                                                                                                                                                                                                                                                                                      |
|:-----------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `SEM1_SoftCast_TX.grc` | Semantic Image Sender: an image file (or a test pattern) is sent analog (SoftCast), digital (QPSK + CRC) or analog then digital. Choices: share of DCT coefficients sent (100, 50, 25 or 12.5 %), maximum size, colour or grayscale, once or continuously. An Image Viewer shows the image being sent |
| `SEM1_SoftCast_RX.grc` | Semantic Image Receiver: preamble, frequency offset, channel, pilots, header; analog reconstruction (MMSE, inverse DCT) and digital image in two Image Viewers; constellation and channel displays; **Added noise amplitude**; the PSNR is shown if the original file is typed in the reference box   |

## Procedure

1.  Run both flowgraphs (866 MHz, low gain). Send the test pattern in **Analog, then digital** mode, then a photo of your own.

2.  Type the original file in the receiver’s reference box. Raise **Added noise amplitude** step by step. For each step, note the SNR in the status line and the PSNR and appearance of both images.

3.  Send 100 %, 50 %, 25 % and 12.5 % of the coefficients at the same noise level. Note the number of packets and the PSNR.

4.  Compare a smooth photo with a picture with sharp edges and text.

## Conclusion

Sending what the image means (its important DCT coefficients, as amplitudes) instead of exact bits removes the cliff of digital transmission. The picture degrades with the noise instead of disappearing, at the price of never being exact. SoftCast needs no learning: its encoder (DCT and λ^−1/4^ scaling) and decoder (MMSE) are designed from the statistics of the image. [Experiment 56](exp56-deep-joint-source-channel-coding-deep-jscc.md) replaces them by a learned encoder and decoder.
