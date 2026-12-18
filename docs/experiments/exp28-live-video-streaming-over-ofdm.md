# Experiment 28: Live Video Streaming over OFDM

!!! info "From the book"
    Part VII, Multicarrier Communications: OFDM and OTFS. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To send live video over the OFDM link of Experiments [24](exp26-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md) and [25](exp27-image-transmission-over-ofdm.md), from a video file, a USB camera or a YouTube stream: each frame is scaled, compressed to JPEG, cut into packets with a header and a CRC, and transmitted; the receiver rebuilds and shows every frame that arrives whole. The experiment measures how the picture size and the JPEG quality set the frame rate, and how the SNR sets the share of frames that are lost.

## What you will learn

-   Why video must be compressed to fit a radio link, and how much: the raw data rate of video against the capacity of the link

-   How JPEG compression works in outline, and how the picture size and the quality setting change the number of bytes per frame

-   How a frame is carried by many packets, and what each packet must carry so that the receiver can put the frame together

-   Why the frame rate adapts to the link when the transmitter always sends the newest frame, and why this keeps the delay short

-   Why a frame of *n* packets is lost much more often than one packet, and why large frames fall off the cliff first

-   How to read video from a file, a camera or a stream with OpenCV and yt-dlp

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver, with antennas at 865–867 MHz at low power, or a cable with a 30–40 dB attenuator; optionally a USB camera on the transmitting PC. **Software:** YESDR Studio with the Deep Radio<sup>®</sup> blocks, the Python packages numpy, Pillow and OpenCV, yt-dlp for YouTube, and the two flowgraphs `VIDEO_TX.grc` and `VIDEO_RX.grc`. The OFDM packet (64-point FFT, 16-sample prefix, 44 data and 4 pilot subcarriers, preamble sent twice, 2 MS/s) is that of [Experiment 26](exp26-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md), with 20 data symbols instead of 4, as in the image link of [Experiment 27](exp27-image-transmission-over-ofdm.md); do Experiments [24](exp26-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md) and [25](exp27-image-transmission-over-ofdm.md) first.

## The flowgraphs

### Transmitter: VIDEO_TX

The **OFDM Video Sender**, an Embedded Python block, does all the work of the transmitter. When the flowgraph starts it starts a capture thread, which reads the source typed in the **Video source** box (a **QT GUI Message Edit Box** connected to its `source` port) and keeps the newest frame. Its `work` function, called by the scheduler whenever the Deep Radio<sup>®</sup> Transmitter needs samples, takes that frame when the previous one has gone out, scales it to the chosen **Picture size**, converts it to gray if asked, compresses it with the chosen **JPEG quality**, and appends the packets to its output queue. Between frames, and while **Transmit** is Off, it outputs zeros. A **Multiply Const** (0.7) sets the level for the **Deep Radio<sup>®</sup> Sink** (2 MS/s, 866 MHz, TX VGA gain slider). A **QT GUI Frequency Sink** shows the transmitted spectrum. The `image` port shows each frame as it is sent, after JPEG compression, in the **Image Viewer** window, and the `info` port writes a status line: the source, the picture size, kB and packets per frame, the frame rate sent, and how much of the 208 kB/s link is in use.

The heart of the sender is short:

```python
def _next_frame(self):
    with self._lock:
        img, n = self._latest, self._latest_n        # newest frame of the source
    now = self.nout / L.FS                           # TX clock: samples sent so far
    if img is None or n == self.last_sent_n or now < self.next_t:
        return False                                 # nothing new, or frame-rate limit
    self.last_sent_n = n
    self.next_t = max(now, self.next_t) + 1.0 / self._fps
    img = L.fit(img, self._max_side)                 # scale, keep the shape
    jpeg = L.encode_jpeg(img, self._quality)         # Pillow JPEG
    self.fid = (self.fid + 1) % 65536                # frame number
    self._queue = np.concatenate([self._queue, L.frame_burst(jpeg, self.fid)])
    return True

def frame_burst(jpeg, fid):                          # n packets, one every 2000 samples
    n = npackets(len(jpeg))
    out = np.zeros(n * PERIOD, dtype=np.complex64)
    for i in range(n):
        f = ofdm_packet(packet_bytes(fid, i, n, jpeg))   # header + piece i + CRC
        out[i * PERIOD:i * PERIOD + len(f)] = f
    return out * (0.9 / PEAK)
```

### Receiver: VIDEO_RX

The front end is that of Experiments [24](exp26-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md) and [25](exp27-image-transmission-over-ofdm.md): the **Deep Radio<sup>®</sup> Source** (1.92 MS/s), a **DC Blocker**, a **Multiply** by a tone at −(Coarse frequency correction), a **Rational Resampler** 25/24 to 2 MS/s, and an **Add** of noise of adjustable amplitude. The **OFDM Video Receiver** finds each packet, removes the frequency offset, equalises, decides the QPSK bits and checks the CRC as in [Experiment 26](exp26-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md). A good packet’s 208 bytes go into the buffer of its frame, at the place given by its piece number. When all pieces of a frame are in, the JPEG is decoded and sent on the `image` port to the **Image Viewer**; older unfinished frames are dropped and counted as lost. A **QT GUI Constellation Sink** shows the equalised QPSK points and a **QT GUI Vector Sink** \|*H*(*k*)\| of the last packet, and the **Received** box shows the status: picture size, frames per second, kB/s, frames shown and lost, good packets and CRC errors, frequency offset and SNR. With **Record received video** On, every frame received is also appended to the file `received_video_<date>_<time>.mjpeg` in the folder of the flowgraph, which `ffplay -f mjpeg <file>` or VLC plays.

**Table 28.3: Flowgraphs and controls**

| **Flowgraph or control**                   | **What it does**                                                                                                                       |
|:-------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------|
| `VIDEO_TX.grc`                             | OFDM Video Sender, Image Viewer (video as sent), Deep Radio<sup>®</sup> Sink, transmitted spectrum                                        |
| Video source                               | File path, camera number, YouTube link or stream address (Table 28.2); press Enter. Empty: test pattern                                |
| Picture size                               | Longer side of the picture: 160, 240, 320, 480 or 640 pixels (the shape is kept)                                                       |
| Colour                                     | Colour or grayscale                                                                                                                    |
| JPEG quality                               | 10–95; higher is sharper but needs more packets per frame                                                                              |
| Frame-rate limit                           | 1–30 frames/s; the link may allow fewer (Equation 28.4)                                                                                |
| Transmit                                   | On, or Off to pause (the frame being sent is finished)                                                                                 |
| `VIDEO_RX.grc`                             | Deep Radio<sup>®</sup> Receiver front end of [Experiment 26](exp26-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md), OFDM Video Receiver, Image Viewer (received video), constellation, \|*H*(*k*)\|, received spectrum |
| Coarse frequency correction                | Brings the offset between the two radios inside ±15.6 kHz (Equation 26.5); set it so that the reported offset is near 0                |
| Detection threshold, Added noise amplitude | As in [Experiment 26](exp26-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md)                                                                                                                    |
| Record received video                      | Off, or On: save every received frame to an .mjpeg file                                                                                |

### Installing the video tools

The receiver needs only numpy and Pillow. The transmitter needs OpenCV for files, cameras and streams, and yt-dlp for YouTube:

```bash
$ sudo apt install python3-opencv ffmpeg
$ pip3 install --user -U yt-dlp
```

Do not install OpenCV with `pip install opencv-python`: that package brings its own copy of Qt, which often stops the YESDR Studio windows from opening; if pip must be used, install `opencv-python-headless`. YouTube changes often, so update yt-dlp when links stop working; recent versions also need a JavaScript runtime such as deno. A clip can always be downloaded first and used as a file:

```bash
$ yt-dlp -f "bv*[height<=480][ext=mp4]" -o clip.mp4 "https://www.youtube.com/watch?v=..."
```

Use your own videos or videos whose licence allows it, and only within the frequency band and power allowed for the laboratory.

## Procedure

### Part A: Set up the link with the test pattern

1.  Connect the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver by antennas at low power or by a cable with a 30–40 dB attenuator. Run `VIDEO_RX.grc` and then `VIDEO_TX.grc`, both at 866 MHz. Leave the Video source empty: the TX window shows the moving test pattern.

2.  On the receiver, adjust the **Coarse frequency correction** until the offset in the Received line is within ±2 kHz, the constellation shows four tight clusters and almost every packet is good. If the reported offset is large, remember that it can wrap round (Equation 26.5): try the slider setting plus and minus 31.25 kHz. Note the setting, and the SNR.

3.  The received window should now show the moving pattern. Note the frame rate at the transmitter and at the receiver.

### Part B: A video file, a camera and YouTube

1.  Type the full path of a short .mp4 file in the Video source box (or drag the file into it) and press Enter. Note the kB per frame and the frame rate.

2.  Connect a USB camera to the transmitting PC, type `0` and press Enter. Wave a hand in front of the camera and estimate the delay between the TX and RX windows.

3.  Type a YouTube link and press Enter. If yt-dlp fails, read the message in the terminal, update yt-dlp, or download the clip and use it as a file.

### Part C: Picture size, quality and frame rate

1.  With the same source (a video file is best, as it repeats), set the frame-rate limit to 30. For each setting of Table 28.4, read kB per frame, packets per frame and the frame rate from the TX status line, and judge the received picture.

2.  Compare the measured frame rate with Equation (28.4). Which settings are limited by the link, and which by the source or the limit?

**Table 28.4: Your measurements of size, quality and frame rate**

| **Size (px)** | **Quality** | **kB per frame** | **Packets** | **Frames/s (TX)** | **Eq. (28.4)** | **Picture** |
|:--------------|:------------|:-----------------|:------------|:------------------|:---------------|:------------|
| 160           | 50          |                  |             |                   |                |             |
| 320           | 20          |                  |             |                   |                |             |
| 320           | 50          |                  |             |                   |                |             |
| 320           | 90          |                  |             |                   |                |             |
| 640           | 50          |                  |             |                   |                |             |
| 640           | 90          |                  |             |                   |                |             |

### Part D: Noise and lost frames

1.  Set 160 px, quality 30. Raise the **Added noise amplitude** on the receiver slowly until frames start to be lost. Note the SNR reported, the CRC errors and the lost frames.

2.  Repeat at 320 px, quality 30 and at 640 px, quality 50, with the same noise. Which setting freezes first? Fill in Table 28.5 and compare the share of frames lost with Equation (28.5), using the share of packets lost as *p*.

3.  Optionally, move the antennas apart or lower the TX gain instead of adding noise.

**Table 28.5: Your measurements of lost packets and lost frames**

| **Setting**  | **Noise ampl.** | **SNR (dB)** | **Packets lost p** | **Frames lost** | **1 − (1 − p)^n^** |
|:-------------|:----------------|:-------------|:-------------------|:----------------|:-------------------|
| 160 px, q 30 |                 |              |                    |                 |                    |
| 320 px, q 30 |                 |              |                    |                 |                    |
| 640 px, q 50 |                 |              |                    |                 |                    |

### Part E: Record

1.  Switch **Record received video** On for 20 seconds, then Off. Play the file with `ffplay -f mjpeg received_video_<…>.mjpeg` and compare it with the source.

## Conclusion

Raw video needs tens of megabits per second, while the OFDM link of this book carries 208 kB/s (1.66 Mb/s), so each frame is compressed to JPEG and carried by a few to a hundred packets, each of which says which frame it belongs to and where its bytes go. Sending always the newest frame lets the frame rate adapt to the link and keeps the delay short: up to 320 px at moderate quality the link carries 25 frames/s, at 640 px about 5–11 frames/s. A frame is shown only if all its packets arrive, so the frame success is the packet success raised to the number of packets: large frames fall off the cliff of digital transmission first, and a smaller or lower-quality picture is both faster and more robust.
