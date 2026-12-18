# Experiment 55: SoftCast Video over OFDM

!!! info "From the book"
    Part XV, Semantic Communications. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To send live video over the OFDM link as analog values instead of bits, in the manner of SoftCast: every group of four frames is transformed by a three-dimensional DCT, the coefficients are scaled according to their importance and placed directly on the subcarriers, and the receiver estimates them by linear MMSE. The experiment compares this semantic video with the digital Motion JPEG video of [Experiment 28](exp28-live-video-streaming-over-ofdm.md) over the same channel, and shows that it degrades gradually instead of freezing.

## What you will learn

-   Why digital video falls off a cliff, and how sending a linear transform of the pixels avoids it

-   How a 3-D DCT over a group of frames concentrates the energy of a video into a few chunks, and how dropping the weakest chunks compresses it

-   Why the gain of each chunk should be proportional to λ^−1/4^, and what equal gains cost

-   How mixing the values across packets turns a lost packet into a little noise everywhere

-   How a small, strongly protected digital header and metadata carry what the receiver must know exactly

-   How the linear MMSE (LLSE) estimate reconstructs the video from the packets that arrived

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver, with antennas at 865–867 MHz at low power, or a cable with a 30–40 dB attenuator; optionally a USB camera. **Software:** YESDR Studio with the Deep Radio<sup>®</sup> blocks, numpy and Pillow, OpenCV and yt-dlp for files, cameras and YouTube (as in [Experiment 28](exp28-live-video-streaming-over-ofdm.md)), and the flowgraphs `SEMV_TX.grc` and `SEMV_RX.grc`. [Experiment 54](exp54-semantic-versus-digital-image-transmission-over-ofdm.md) introduced the analog (SoftCast) idea for a still picture and [Experiment 28](exp28-live-video-streaming-over-ofdm.md) the digital video link; do both first.

## The flowgraphs

### Transmitter: SEMV_TX

The **Semantic Video Sender (SoftCast)** is an Embedded Python block with three threads. The capture thread reads the source typed in the **Video source** box exactly as in [Experiment 28](exp28-live-video-streaming-over-ofdm.md) (Table 28.2: empty for the test pattern, a file, a camera number or a YouTube link) and keeps the newest frame. The encoder thread takes a frame every 1/(frame rate) seconds, crops and scales it to the chosen **Picture size**, and after four frames builds the GOP: 3-D DCT, chunks, chunk powers, gains, interleaving and mixing, the 6 metadata packets and the analog packets. The block’s `work` function only hands the finished packets to the **Deep Radio<sup>®</sup> Sink** (2 MS/s, 866 MHz) through a **Multiply Const** of 0.7. The **Image Viewer** shows what the chunks that fit can carry (the GOP decoded without noise), so that the loss from dropping chunks can be seen apart from the loss from the channel, and the status line gives the size, frame rate, packets per GOP, chunks sent and the allocation.

```python
def encode_gop(frames, colour, alloc, nan, table, parts):
    Y, Cb, Cr = rgb_to_ycc(np.stack(frames))              # 4 frames
    ymean = int(round(Y.mean()))
    chans = [dct3(Y - ymean), dct3(down2(Cb)), dct3(down2(Cr))]   # 3-D DCT
    layout, csz = chunk_layout(W, H, colour)              # fixed order, low to high
    blocks = np.array([chans[c][t, by*hb:(by+1)*hb, bx*wb:(bx+1)*wb].reshape(-1)
                       for c, t, by, bx in layout])       # 384 chunks x 1200 values
    codes = lam_code(np.mean(blocks ** 2, axis=1))        # chunk powers, 1 byte each
    for p in parts:                                       # refresh the shared table
        table[p*16:(p+1)*16] = codes[p*16:(p+1)*16]
    K = min(len(layout), nan * SLOTS // csz)              # chunks that fit (52.3)
    g = gains(code_lam(table[:K]), alloc, K * csz)        # g ~ lambda^(-1/4) (52.4)
    vals = np.zeros(nan * SLOTS)
    vals[interleaver(K * csz, nan * SLOTS)] = (g[:, None] * blocks[:K]).reshape(-1)
    X = vals.reshape(nan, SLOTS)
    for r0, r1 in groups(nan):                            # mix across 8 packets
        X[r0:r1] = group_mixer(r1 - r0) @ X[r0:r1]
    return (X @ mixer().T).reshape(-1)                    # and within each packet
```

### Receiver: SEMV_RX

The front end is that of Experiments [24](exp26-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md) to [26](exp28-live-video-streaming-over-ofdm.md) (DC blocker, coarse frequency correction, resampler to 2 MS/s, optional added noise). The **Semantic Video Receiver (SoftCast)** finds packets by the normalised correlation with the preamble: both copies must match the known preamble better than the **Detection threshold** (0.6, on a scale where 1 is a perfect match and noise gives about 0.1), which works at any signal level, unlike the level threshold of [Experiment 26](exp26-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md). It decodes the header, collects the analog values and noise levels of each GOP, and passes the GOP to a decoder thread, which computes Equation (55.6) and the inverse DCT; the frames are then shown one by one at the frame rate. The constellation sink shows the equalised values of the last packet: the four QPSK points of the header and the cloud of analog values. The status gives the size, the GOP number, the analog packets received, the chunks sent, the channel SNR measured from the headers, the frequency offset and the frames shown. Until the receiver has all 24 metadata parts (one second or so after starting) it shows nothing.

**Table 55.2: Flowgraphs and controls**

| **Flowgraph or control**    | **What it does**                                                                                                          |
|:----------------------------|:--------------------------------------------------------------------------------------------------------------------------|
| `SEMV_TX.grc`               | Semantic Video Sender, Image Viewer (what the chunks sent can carry), Deep Radio<sup>®</sup> Sink, transmitted spectrum      |
| Video source                | As in [Experiment 28](exp28-live-video-streaming-over-ofdm.md): file path, camera number, YouTube link or stream; empty for the test pattern                         |
| Picture size                | 320 × 240 or 160 × 120 (the picture is cropped to 4:3)                                                                    |
| Colour                      | Colour (Y, Cb, Cr) or grayscale (Y only: 256 chunks per GOP)                                                              |
| Power allocation            | SoftCast (*g* ∝ λ^−1/4^) or equal gains                                                                                   |
| Frame rate                  | 5–25 frames/s; a lower rate gives more packets per GOP, so more chunks fit (Equation 55.3)                                |
| Transmit                    | On, or Off to pause                                                                                                       |
| `SEMV_RX.grc`               | Deep Radio<sup>®</sup> Receiver front end, Semantic Video Receiver, Image Viewer (received video), constellation, \|*H*(*k*)\|, received spectrum |
| Coarse frequency correction | As in [Experiment 26](exp26-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md): set it so that the reported offset is near 0                                                         |
| Detection threshold         | Preamble match needed to accept a packet (0.3–0.9, default 0.6)                                                           |
| Added noise amplitude       | Noise added before the receiver block, to lower the SNR                                                                   |

## Procedure

### Part A: Set up the link

1.  Connect the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver by antennas at low power or by a cable with a 30–40 dB attenuator. Run `SEMV_RX.grc` and `SEMV_TX.grc` at 866 MHz with the test pattern, 320 × 240, colour, SoftCast allocation, 25 frames/s.

2.  Adjust the **Coarse frequency correction** until the offset is near 0 and the four QPSK points of the header are tight in the constellation; the analog values form a round cloud around them. After about a second the received video appears. Note the channel SNR and the analog packets per GOP.

3.  Compare the received video with the TX window. Which details are missing even at high SNR, and why (Equation 55.3)?

### Part B: Lower the SNR

1.  Choose a video file or a camera. Raise the **Added noise amplitude** on the receiver step by step. At each step note the channel SNR and describe the picture: sharp, slightly noisy, noisy but usable, unusable. Fill in Table 55.3.

2.  Repeat the same steps with `VIDEO_TX.grc` and `VIDEO_RX.grc` of [Experiment 28](exp28-live-video-streaming-over-ofdm.md) (320 px, quality 40) and the same noise amplitudes. At which SNR does the digital video freeze? Compare the two columns.

**Table 55.3: Your observations of semantic and digital video against SNR**

| **Noise ampl.** | **SNR (dB)** | **Semantic: picture** | **Semantic: packets** | **Digital (Exp. 28)** |
|:----------------|:-------------|:----------------------|:----------------------|:----------------------|
| 0               |              |                       |                       |                       |
|                 |              |                       |                       |                       |
|                 |              |                       |                       |                       |
|                 |              |                       |                       |                       |
|                 |              |                       |                       |                       |

### Part C: Allocation, size and frame rate

1.  At a noisy but usable SNR, switch **Power allocation** between SoftCast and equal gains. Which details disappear with equal gains?

2.  Switch to 160 × 120, and then to 12 frames/s at 320 × 240. How many chunks are sent now (status line)? How does the picture change at high and at low SNR?

3.  Switch to grayscale. How many chunks are there per GOP, and how many fit?

### Part D: Two receivers

1.  If two receivers are available, place one near the transmitter and one far away (or add different noise to each). Both receive the same transmission: compare the pictures. What would a digital link have to do to serve both?

## Conclusion

Semantic video sends a linear transform of the pixels instead of bits. A 3-D DCT over four frames concentrates the energy, the weakest chunks are dropped to fit the bandwidth, each chunk is scaled by λ^−1/4^, and the values are mixed across and within packets and placed directly on the subcarriers; the receiver estimates them by linear MMSE. Over the same OFDM link as the digital video of [Experiment 28](exp28-live-video-streaming-over-ofdm.md), the semantic video gave a usable picture from 6 dB and improved by about a decibel of PSNR for each decibel of SNR, while the digital video stayed frozen up to 15 dB and then jumped to the fixed quality of its JPEG setting. What must arrive exactly, the packet header and the chunk powers, is sent digitally and strongly protected; everything else is allowed to be noisy.
