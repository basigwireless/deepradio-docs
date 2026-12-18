# Experiment 54: Semantic versus Digital Image Transmission over OFDM

!!! info "From the book"
    Part XV, Semantic Communications. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To send the same picture over the same OFDM radio link in two ways, as ordinary digital data (bytes, CRC and QPSK) and as analog “semantic” values (the DCT of the picture placed directly on the subcarriers, with no bits), and to compare what the receiver shows as the channel gets worse or packets are lost.

## What you will learn

-   Why a digital link has a cliff, and why a link that sends analog values degrades gradually instead

-   How a picture is turned into analog values: YCbCr, a 2D discrete cosine transform (DCT), chunks, and a power allocation that follows the importance of each chunk

-   Why the transmit gain of a chunk should be proportional to λ\^(−1/4), where λ is the power of the chunk

-   How mixing packets with a Hadamard transform and reconstructing with an MMSE estimate makes a lost packet cost a little noise everywhere, not a hole

-   How the same OFDM packet carries digital or analog payloads, and how the header and the metadata are protected

-   How to read the receiver: the two image windows, the PSNR, the constellation of analog values, and the number of packets

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver (the Deep Radio<sup>®</sup> Source), with antennas or a cable and a 30–40 dB attenuator. **Software:** YESDR Studio with the Deep Radio<sup>®</sup> blocks, the Python packages numpy and Pillow, and the two flowgraphs `SEM_TX.grc` and `SEM_RX.grc`. The OFDM numbers (64-point FFT, 16-sample prefix, 48 used subcarriers, 2 MS/s) are those of [Experiment 26](exp26-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md), which should be done first; this experiment replaces the text message by a picture.

## The flowgraphs

### Transmitter: SEM_TX

Figure 54.5 is the transmitter flowgraph. A **QT GUI Message Edit Box** takes the **Image file** (a full path, or drag the file onto the box and press Enter; empty means the built-in colour test pattern of 320 × 240 pixels, with colour bars, a ramp and a circle). The **Semantic Image Sender** is an Embedded Python block that loads the picture, scales it so that its longer side is at most the chosen size, builds the complete burst of packets, and sends it each time the **SEND IMAGE** button is pressed. The same block shows the picture being sent in a separate window through the **Image Viewer** block. The burst is scaled by 0.7 and sent to the **Deep Radio<sup>®</sup> Sink** at 2 MS/s and 866 MHz, and a **QT GUI Frequency Sink** shows the transmitted spectrum.

![Transmitter flowgraph (SEM_TX)](images/exp54-fig1.webp)

*Figure 54.5: Transmitter flowgraph (SEM_TX)*

**Controls of the transmitter**

| **Control**                              | **Options**                                               | **Meaning**                                                                                                              |
|:-----------------------------------------|:----------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------|
| What to send (mode)                      | Analog only; Digital only; Analog, then digital (compare) | Mode 0, 1 or 2. In mode 2 the analog packets come first, then the digital packets, over the same channel.                |
| Analog: DCT coefficients sent (fraction) | 100 % (best quality), 50 %, 25 %, 12.5 % (fewest packets) | Share of the coefficients that are sent as analog values. Fewer coefficients means fewer packets and a blurrier picture. |
| Maximum size (longer side)               | 100, 200, 320, 640 px, original size                      | The picture is scaled so that its longer side is at most this; larger pictures take longer to send.                      |
| Colour                                   | Colour, Grayscale                                         | A gray picture has one channel and needs a third of the packets.                                                         |
| Transmit mode                            | Once on each SEND click, Continuous (repeat)              | Continuous repeats the burst until stopped.                                                                              |
| Centre frequency, TX VGA gain            | 70 MHz – 1.7 GHz (866 MHz), 0 – 47 dB (20)                | As in [Experiment 26](exp26-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md). Use a low gain and the licence-exempt 865–867 MHz band.                                             |

The block prints a summary line in the terminal when the picture is ready and when SEND is pressed, for example `200 x 133 colour; analog 100% of coefficients: about 64 packets (+42 metadata); digital: 459 packets; total 565 packets = 0.57 s`. The core of the analog encoder, which implements Equations (54.2) to (54.5), is:

```python
chans = [dct2(x) for x in to_ycc(img)]                 # YCbCr, then 2D DCT of each channel
lf = [np.round(X[:LF, :LF]).astype('>i2') for X in chans]  # 8 x 8 low-frequency block -> metadata
for X in chans: X[:LF, :LF] = 0.0
sl = chunk_slices(h, w)                                # 16 x 16 chunks per channel
var = np.array([[np.mean(X[s] ** 2) for s in sl] for X in chans])   # lambda_i (51.3)
order = np.argsort(-var, axis=None)                    # most energetic chunks first
# keep chunks until 'fraction' of all coefficients is used; the others get code 0
codes = [lam_code(var.flat[k]) if keep[k] else 0 for k in range(var.size)]
items, total, perm = layout(w, h, c, codes)            # gains g = alpha * lambda**-0.25 (51.5)
v = np.zeros(total)
for ch, s, g, lam, n in items:
    v[pos:pos + n] = g * chans[ch][s].reshape(-1)      # scale every chunk by its gain
v = np.clip(v, -CLIP, CLIP)
tx[perm] = v                                           # interleave
# mix_packets(): Hadamard mixture of groups of K_HAD = 8 packets (51.6)
```

### Receiver: SEM_RX

Figure 54.6 is the receiver flowgraph. As in [Experiment 26](exp26-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md), the **Deep Radio<sup>®</sup> Source** (1.92 MS/s) feeds a **DC Blocker**, a **Multiply** by the tone of the **Signal Source** at −(Coarse frequency correction) applies the coarse correction, and a **Rational Resampler** (25/24) converts to 2 MS/s; a **Noise Source** and **Add** let you lower the SNR. The **Semantic Image Receiver** block finds the packets with the preamble matched filter, removes the offset, measures the channel, equalises, decodes the header, and routes each packet by its type: digital packets are checked by CRC and put into place, the metadata copies are combined, and the analog packets are kept with their noise variances. About five times a second it runs the MMSE reconstruction and sends the results to its three message ports.

![Receiver flowgraph (SEM_RX)](images/exp54-fig2.webp)

*Figure 54.6: Receiver flowgraph (SEM_RX)*

The two **Image Viewer** blocks open two windows: *Deep Radio<sup>®</sup> RX - ANALOG (semantic) image* and *Deep Radio<sup>®</sup> RX - DIGITAL image*, each with a status line showing the number of packets, the SNR, the frequency offset, the number of CRC errors and, if you gave the original image, the PSNR. A completed analog or digital picture is also saved in the working folder as `analog_N_WxH.png` or `digital_N_WxH.png`. The **Status** box repeats the information as a single line. The block’s other outputs go, through **Keep 1 in N**, to the **QT GUI Constellation Sink**, which shows the 704 payload values of the last packet: four tight clusters for a digital packet and a Gaussian-like cloud for an analog one (Figure 54.7); and, through **Stream to Vector**, to the **QT GUI Vector Sink**, which shows \|*H*(*k*)\|. The box **Original image file for PSNR** takes the same path as at the transmitter, or the word `test` for the test pattern, and press Enter.

The reconstruction of the analog values is the MMSE estimate of Equation (54.7), for each group of eight packets, computed for every value position at once:

```python
for g in range(na // K_HAD):
    rows = [r for r in range(K_HAD) if g * K_HAD + r in packets]   # packets of the group that arrived
    A  = Hm[rows]                                                   # their Hadamard rows (m x 8)
    Y  = np.stack([packets[g * K_HAD + r][0] for r in rows])        # received values
    Nv = np.stack([packets[g * K_HAD + r][1] for r in rows])        # their noise variances
    AP = A[None, :, :] * Pg.T[:, None, :]                           # A P (prior power g^2 * lambda)
    C  = AP @ A.T[None, :, :]                                       # A P A^T
    C[:, np.arange(len(rows)), np.arange(len(rows))] += Nv.T        # + N
    est[g] = np.einsum('nmk,nm->kn', AP, np.linalg.solve(C, Y.T[:, :, None])[:, :, 0])
# then: de-interleave, divide by the gains, put back the 8 x 8 low frequencies, inverse DCT
```

![Payload values of one packet, as the constellation sink shows them: digital QPSK, and analog at two noise levels](images/exp54-fig3.webp)

*Figure 54.7: Payload values of one packet, as the constellation sink shows them: digital QPSK, and analog at two noise levels*

**Controls of the receiver**

| **Control**                            | **Options / range**                        | **Meaning**                                                                                                        |
|:---------------------------------------|:-------------------------------------------|:-------------------------------------------------------------------------------------------------------------------|
| Centre frequency, RX gain              | 70 MHz – 1.7 GHz (866 MHz), 0 – 49 dB (35) | As at the transmitter; set the gain so that the packets are well above the noise without overloading the receiver. |
| Coarse frequency correction            | −50 to +50 kHz (−16 kHz)                   | Brings the offset inside the range of ±15.6 kHz; the status line shows the offset that the packets measure.        |
| Added noise amplitude (lowers the SNR) | 0 – 0.5                                    | Gaussian noise added after the resampler; the SNR that the receiver reports falls.                                 |
| Detection threshold                    | 1.5 – 20 times the noise level (4)         | Level at which the packet search starts.                                                                           |
| Original image file for PSNR           | path, or the word test                     | Enter the original to see the PSNR of the pictures. The picture is scaled to the received size if needed.          |

Use the licence-exempt 865–867 MHz band at low power, or connect the radios by a cable with a 30–40 dB attenuator, as in the other transmit experiments.

### How the receiver works, step by step

The front end of the receiver (Figure 54.6) is the same as in [Experiment 26](exp26-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md). The Semantic Image Receiver then turns packets into pictures.

**Step 1 – Front end.** The Deep Radio<sup>®</sup> Source (1.92 MS/s) feeds a DC Blocker, the coarse frequency correction (Multiply by the Signal Source tone), the Rational Resampler (25/24, to 2 MS/s) and the optional test noise, exactly as in Steps 1 to 4 of [Experiment 26](exp26-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md).

**Step 2 – Finding each packet.** The Semantic Image Receiver detects each packet with the preamble matched filter, measures and removes the remaining frequency offset from the two preamble copies, estimates the channel on every used subcarrier, and equalises the OFDM symbols, as in [Experiment 26](exp26-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md). The status line shows the measured SNR and offset.

**Step 3 – Reading the header.** The 11-byte header is one OFDM symbol of QPSK, sent four times with the subcarriers in a different order each time. The receiver undoes the four orders, averages the copies weighted by \|*H*~k~\|^2^, and checks the CRC-16. The header gives the packet type (digital, metadata or analog), the picture number, the width, height and number of colour channels, and the packet number. A packet whose header fails is discarded.

**Step 4 – Routing by type.**

-   **Digital packets:** the payload values are decided as QPSK (four clusters in the Constellation Sink), the bits are checked with the CRC, and a packet that passes is put in its place in the digital picture. A packet that fails is discarded, and its part of the picture stays missing: this is the “cliff” of digital transmission.

-   **Metadata packets:** the metadata (the chunk codes and the 64 low-frequency DCT coefficients of each colour channel) fills 7 digital packets, and the whole set is sent six times. The receiver combines the six copies of each packet before checking its CRC. The analog picture cannot be reconstructed until all seven metadata packets have been recovered.

-   **Analog packets:** the payload values are kept as they are (a Gaussian-like cloud in the Constellation Sink), together with the noise variance measured for that packet. Nothing is decided at this point, so noise causes small errors in the values instead of lost packets.

**Step 5 – MMSE reconstruction (Equation 54.7).** About five times a second, the receiver reconstructs the analog values. For each group of eight analog packets that were combined with the Hadamard matrix at the transmitter (Equation 54.6), it uses the packets of the group that have arrived, their Hadamard rows *A*, the expected power of each value *P* (from the chunk powers and gains) and the measured noise *N*. If a packet is lost, its row is simply missing from *A*, and the estimate degrades a little, instead of leaving a hole in the picture.

**Step 6 – Back to a picture.** The estimated values are de-interleaved and divided by their gains *g*~i~ (Equation 54.5) to give the DCT coefficients; the 8 × 8 low-frequency coefficients, received digitally in the metadata, are put back in their places; the inverse DCT (the inverse of Equation 54.2) gives the Y, Cb and Cr planes; and the inverse of Equation (54.1) gives the RGB picture.

**Step 7 – Display and quality.** The two Image Viewer windows show the analog and the digital picture as they build up, with the packet count, SNR, offset and CRC errors. If the original image is given, the PSNR of each picture is calculated with Equation (54.9) and shown in the status line, so the two methods can be compared at the same SNR.

## Procedure

1.  Open both flowgraphs. Set both **Centre frequencies** to 866 MHz, a low **TX VGA gain**, and connect the radios by a cable with a 30–40 dB attenuator. In the transmitter set **What to send** to *Analog, then digital (compare)*, the **Maximum size** to 200 px, and leave the image file empty (the test pattern), or give the path of a picture of your own.

2.  Run the receiver, then the transmitter, and in the receiver box **Original image file for PSNR** type `test` (or the same path as at the transmitter) and press Enter. The transmitter window shows the picture that will be sent and the number of packets.

3.  Press **SEND IMAGE**. The analog window fills in within a fraction of a second, and the digital window fills in line by line, grey where bytes have not yet arrived, taking about four times as long. Read the packet counts, the SNR and the PSNR from the two status lines.

4.  Repeat with **Analog: DCT coefficients sent** set to 50 %, 25 % and 12.5 %. Note the number of packets and the PSNR, and compare the pictures. Which details are lost first?

5.  Set the fraction back to 100 % and raise the **Added noise amplitude** in steps. At each step press SEND IMAGE, and note the SNR that the receiver reports, the PSNR of the analog picture, and the number of digital packets that arrive. Find the SNR at which the digital picture first has missing parts, and the SNR at which the analog picture can no longer be decoded.

6.  Look at the constellation. For a digital packet you see four clusters; send a digital-only picture (mode 1) to see them. For an analog packet the 704 values form a cloud with a Gaussian-like spread (Figure 54.7). Explain why.

7.  With the noise at its lowest, lose packets on purpose, for example by briefly disconnecting the cable or covering the antenna during the burst, or by lowering the transmit gain during it. Compare the two pictures with Figure 54.10.

8.  Change the **Maximum size** to 100, 320 and 640 px and the **Colour** setting to Grayscale. Note how the number of packets, and so the air time, changes for the analog and the digital paths.

9.  Send the picture of your own, one with sharp text or fine texture and one that is smooth, and compare the packets needed and the PSNR for each at a given fraction.

## Conclusion

The same OFDM packet can carry bits or analog values. Bits give an exact copy if the SNR is above a threshold and a ruined picture below it. Analog values, in which the DCT of the picture is sent directly with a power that follows λ\^(−1/4), give a picture whose quality follows the SNR smoothly, with no threshold to choose, and which is little affected by lost packets because Hadamard mixing and an MMSE receiver turn a loss into noise. The price is that the result is never exact, that the metadata must get through, and that for a good channel a coding system with compression can do better. A link for pictures, video or sensor data, where a gradual loss of quality is acceptable and the channel varies, is a case for the analog path; a link for files is a case for the digital path.
