# Experiment 25: Image Transmission over OFDM

!!! info "From the book"
    Part VII, Multicarrier Communications: OFDM and OTFS. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To send a colour or grayscale picture of any size over the OFDM link of [Experiment 24](exp24-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md): the pixels are cut into packets that each carry the picture number, its size and the position of their bytes, protected by a CRC-16. The receiver puts every correct packet in its place and leaves the missing parts gray. The experiment measures how the SNR decides how much of the picture arrives, and how repeating the picture fills in the holes.

## What you will learn

-   How a picture becomes bytes, and how many OFDM packets and how much time it takes

-   What a packet must carry so that the receiver can place it without any other information, and why each packet has its own CRC

-   Why a lost packet costs only a strip of the picture when the pixels are sent uncompressed

-   How repeating the picture (Continuous mode) fills in lost packets, and how many repeats a given SNR needs

-   How to read the receiver: the image window, the packet counts, the constellation, \|*H*(*k*)\| and the saved picture

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver, with antennas at 865–867 MHz at low power, or a cable with a 30–40 dB attenuator. **Software:** YESDR Studio with the Deep Radio<sup>®</sup> blocks, the Python packages numpy and Pillow, and the two flowgraphs `IMGC_TX.grc` and `IMGC_RX.grc`. The OFDM packet (64-point FFT, 16-sample prefix, 44 data and 4 pilot subcarriers, preamble sent twice, 2 MS/s) is that of [Experiment 24](exp24-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md), with 20 data symbols instead of 4; do [Experiment 24](exp24-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md) first.

## The flowgraphs

### Transmitter: IMGC_TX

The **OFDM Colour Image Sender** is an Embedded Python block. A **QT GUI Message Edit Box** sends it the path of a picture file (any format Pillow reads: PNG, JPEG, BMP, …; a full path, or drag the file into the box, then press Enter); an empty path gives a built-in colour test pattern with colour bars, gradients, a circle and a checkerboard. The block scales the picture to the **Maximum size**, converts it to gray if **Colour** is set to grayscale, and builds all its packets at once. It outputs zeros until **SEND IMAGE** is pressed, and then the whole picture once; in the **Continuous** mode of the Transmit mode chooser it repeats the picture without pause. The output is normalised to a peak of 0.9, scaled by 0.7 and sent to the **Deep Radio<sup>®</sup> Sink** (2 MS/s, 866 MHz, TX VGA gain slider). A **QT GUI Frequency Sink** shows the transmitted spectrum, and an **Image Viewer** block opens a window with the picture being sent and its size, number of packets and time.

The packets of a picture are built in a few lines:

```python
def packet_bytes(img_id, w, h, c, seq, data):
    chunk = data[seq * PAYLOAD:(seq + 1) * PAYLOAD]          # 209 picture bytes
    chunk = chunk + bytes(PAYLOAD - len(chunk))              # pad the last packet
    body = bytes([img_id & 0xFF, w >> 8, w & 0xFF, h >> 8, h & 0xFF, c,
                  seq >> 16, (seq >> 8) & 0xFF, seq & 0xFF]) + chunk
    k = crc16(body)
    return body + bytes([k >> 8, k & 0xFF])                  # 220 bytes

def image_burst(img, img_id):                                # all packets, 1 per ms
    h, w = img.shape[:2]
    c = 1 if img.ndim == 2 else img.shape[2]
    data = img.astype(np.uint8).tobytes()                    # row by row, R G B
    n = npackets(w, h, c)
    out = np.zeros(n * PERIOD, dtype=np.complex64)
    for seq in range(n):
        f = frame(packet_bytes(img_id, w, h, c, seq, data))  # OFDM packet
        out[seq * PERIOD:seq * PERIOD + len(f)] = f
    return out
```

### Receiver: IMGC_RX

The front end is that of [Experiment 24](exp24-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md): the **Deep Radio<sup>®</sup> Source** (1.92 MS/s), a **DC Blocker**, a **Multiply** by a tone at −(Coarse frequency correction), a **Rational Resampler** 25/24 to 2 MS/s, and an **Add** of noise of adjustable amplitude. The **OFDM Colour Image Receiver** detects and decodes each packet and places it in the picture. Its `image` port sends the picture as received so far to an **Image Viewer** window up to 10 times a second, and its `info` port writes the status to the **Status** box: the picture size and mode, packets received out of *n* and the percentage, good packets, CRC errors, frequency offset and SNR. When the last missing packet arrives, the picture is saved as `received_<number>_<W>x<H>.png` in the folder of the flowgraph. A **QT GUI Constellation Sink** shows the equalised QPSK points of the last packet, a **QT GUI Vector Sink** its channel \|*H*(*k*)\|, and a **QT GUI Frequency Sink** the received spectrum.

**Table 25.2: Flowgraphs and controls**

| **Flowgraph or control**                   | **What it does**                                                                                                                                        |
|:-------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------|
| `IMGC_TX.grc`                              | OFDM Colour Image Sender, Image Viewer (picture being sent), Deep Radio<sup>®</sup> Sink, transmitted spectrum                                             |
| Image file                                 | Path of the picture, then Enter; empty: colour test pattern                                                                                             |
| Maximum size                               | Longer side after scaling: 100, 200 or 320 pixels                                                                                                       |
| Colour                                     | Colour (RGB) or grayscale (3 times fewer packets)                                                                                                       |
| SEND IMAGE, Transmit mode                  | One pass of the whole picture per click, or Continuous (repeat, fills in lost packets)                                                                  |
| `IMGC_RX.grc`                              | Deep Radio<sup>®</sup> Receiver front end of [Experiment 24](exp24-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md), OFDM Colour Image Receiver, Image Viewer (picture received), status, constellation, \|*H*(*k*)\|, received spectrum |
| Coarse frequency correction                | Brings the offset between the two radios inside ±15.6 kHz (Equation 24.5); set it so that the reported offset is near 0                                 |
| Detection threshold, Added noise amplitude | As in [Experiment 24](exp24-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md)                                                                                                                                     |

## Procedure

### Part A: Set up the link with the test pattern

1.  Connect the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver by antennas at low power or by a cable with a 30–40 dB attenuator. Run `IMGC_RX.grc` and then `IMGC_TX.grc`, both at 866 MHz. Leave the image file empty and set Transmit mode to Continuous.

2.  On the receiver, adjust the **Coarse frequency correction** until the reported offset is within ±2 kHz, the constellation shows four tight clusters and almost every packet is good. If the reported offset is large, remember that it can wrap round (Equation 24.5): try the slider setting plus and minus 31.25 kHz.

3.  Watch the picture build up in the received window. Note the time it takes, the SNR, and the name of the saved file.

### Part B: Your own picture

1.  Set Transmit mode to *Whole image once on each SEND click*. Type the path of a photograph in the Image file box and press Enter; the TX window shows the scaled picture, its size and number of packets.

2.  Press SEND IMAGE once. How much of the picture arrived? Press it again: do the holes fill in?

3.  For each Maximum size and both colour modes, note the number of packets and the time from the TX window, and compare with Equation (25.2). Fill in Table 24.3.

**Table 25.3: Your measurements of size and time**

| **Maximum size** | **Colour** | **W × H** | **Packets** | **Eq. (25.2)** | **Time (s)** |
|:-----------------|:-----------|:----------|:------------|:---------------|:-------------|
| 100              | colour     |           |             |                |              |
| 200              | colour     |           |             |                |              |
| 320              | colour     |           |             |                |              |
| 320              | gray       |           |             |                |              |

### Part C: Noise, lost packets and repeats

1.  With a 320-pixel colour picture in single-click mode, raise the **Added noise amplitude** on the receiver until the CRC errors are about one in five packets. Press SEND IMAGE once and save a screenshot of the received picture. Note the share of packets received and the SNR.

2.  Press SEND IMAGE again, several times, and note the share after each pass. Compare with Equation (25.3), using the share after the first pass as *q*. How many passes did the picture need to complete? Compare with Equation (25.4).

3.  Repeat at a higher and a lower noise level. Fill in Table 24.4.

**Table 25.4: Your measurements of packets received against passes**

| **Noise ampl.** | **SNR (dB)** | **Pass 1 (%)** | **Pass 2 (%)** | **Pass 3 (%)** | **Passes to complete** |
|:----------------|:-------------|:---------------|:---------------|:---------------|:-----------------------|
|                 |              |                |                |                |                        |
|                 |              |                |                |                |                        |
|                 |              |                |                |                |                        |

## Conclusion

A picture is sent over the OFDM link as its raw pixel bytes, 209 per packet, one packet per millisecond: a 320-pixel colour picture takes about a second. Each packet carries the picture number, the size, the colour mode, its position and a CRC-16, so the receiver can place every correct packet without any other information and simply leaves the missing ones gray. A lost packet costs only a strip of pixels, and repeating the picture fills in the holes: the share missing falls as (1 − *q*)^*k*^ with the number of passes *k*, so even when half the packets are lost the picture completes after about ten passes.
