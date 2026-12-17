# Experiment 55: Semantic Video Calling: Sending Face Landmarks

!!! info "From the book"
    Part XV, Semantic Communications. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To make a video call over the OFDM link in which the pixels of the face are not sent at all: the transmitter finds 478 landmarks of the face in every camera frame with MediaPipe Face Mesh, sends 154 of them in a few strongly protected packets, and sends a picture of the caller, a keyframe, only now and then. The receiver moves the face in the keyframe to follow the landmarks. The experiment measures the bit rate and the SNR this needs, compared with the JPEG video of [Experiment 27](exp27-live-video-streaming-over-ofdm.md).

## What you will learn

-   How a face is described by landmarks, and how 154 points of 2 bytes each carry its pose and expression

-   How a keyframe is moved by a piecewise-affine warp over a Delaunay triangulation of its landmarks

-   Why landmarks can be protected far more strongly than pixels, and how much SNR and bit rate that saves

-   How sending the keyframe several times lets the receiver collect it at low SNR

-   What such a call cannot show: anything that is not in the keyframe and not described by the landmarks

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver, with antennas at 865–867 MHz at low power, or a cable with a 30–40 dB attenuator; a USB camera on the transmitting PC. **Software:** YESDR Studio with the Deep Radio<sup>®</sup> blocks, numpy, Pillow and OpenCV on both PCs, MediaPipe on the transmitting PC (`pip3 install mediapipe`), and the flowgraphs `SEMCALL_TX.grc` and `SEMCALL_RX.grc`. MediaPipe 0.10 has the face model built in; newer versions need the file `face_landmarker.task` in the folder of the flowgraph:

```bash
$ wget https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task
```

Do Experiments [26](exp27-live-video-streaming-over-ofdm.md), [52](exp53-softcast-video-over-ofdm.md) and [53](exp54-task-oriented-video-sending-detections-not-pixels.md) first.

## The flowgraphs

### Transmitter: SEMCALL_TX

The **Semantic Video Call Sender** reads the first USB camera by default (or the source typed in the **Video source** box, as in [Experiment 27](exp27-live-video-streaming-over-ofdm.md)). Its processing thread takes a frame **Landmark frames per second** times a second, finds the landmarks with MediaPipe, and queues the landmark packets, **Copies** times. When a keyframe is due (at the start, every **New keyframe** seconds, or on **Send keyframe now**), it compresses the frame to a JPEG of the chosen **Keyframe size**, adds its landmarks, and queues the keyframe packets 4 times; these go out only in the slots that the landmark packets leave free. **Protection** chooses the normal (every bit 4 times) or the strong (8 times) packets, for landmarks and keyframes alike. The **Image Viewer** shows the camera with the landmarks being sent, and the status line the bytes per frame, the keyframes sent and, for comparison, the size of a JPEG frame of the same picture. If MediaPipe or its model file is missing, the status says so and the transmitter sends “no face” packets.

```python
pts = finder(img)                                  # 154 x 2 landmarks (0..1) or None
self.frame = (self.frame + 1) % 65536
if want_key:                                       # the picture and its own landmarks
    small = L.fit_side(img, self._key_size)
    raws = L.key_packets(self.kid, L.encode_jpeg(small, 50), pts, self._strong)
    self._lo = [L.coded_packet(r, rep) for r in raws] * self.KEY_REPEATS
pk = [L.coded_packet(r, rep) for r in L.lm_packets(self.frame, self.kid, pts, self._strong)]
self._hi += pk * self._copies                      # sent before any keyframe packet
```

### Receiver: SEMCALL_RX

The front end and the packet detection are those of Experiments [52](exp53-softcast-video-over-ofdm.md) and [53](exp54-task-oriented-video-sending-detections-not-pixels.md). The **Semantic Video Call Receiver** updates the 22 (or 8) landmarks of every correct landmark packet, collects keyframe packets until a keyframe is complete, triangulates it, and draws each new frame in a thread of its own. **View** chooses the animated keyframe, the wireframe of the landmarks alone, or both. Before the first keyframe the receiver shows the wireframe; if no landmarks arrive for a second it shows the last keyframe darkened. The status gives the landmark frames per second, the keyframes received and their age, the packet counts, the SNR and the frequency offset.

**Table 55.2: Flowgraphs and controls**

| **Flowgraph or control**                                                | **What it does**                                                                                                         |
|:------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------|
| `SEMCALL_TX.grc`                                                        | Semantic Video Call Sender, Image Viewer (camera with landmarks), Deep Radio<sup>®</sup> Sink, transmitted spectrum         |
| Video source                                                            | 0 = first USB camera (default); a video file with a face or a YouTube link, as in [Experiment 27](exp27-live-video-streaming-over-ofdm.md)                          |
| Protection                                                              | Normal (7 packets of 55 bytes per frame) or strong (20 packets of 27 bytes)                                              |
| Copies                                                                  | Each landmark packet sent 1 or 2 times                                                                                   |
| New keyframe, Keyframe size, Send keyframe now                          | Every 5, 10 or 30 s, or only on the button; 320 or 160 pixels                                                            |
| Landmark frames per second                                              | 1–25                                                                                                                     |
| `SEMCALL_RX.grc`                                                        | Deep Radio<sup>®</sup> Receiver front end, Semantic Video Call Receiver, Image Viewer (the call), constellation, \|*H*(*k*)\|, received spectrum |
| View                                                                    | Animated face, wireframe only, or both                                                                                   |
| Coarse frequency correction, Detection threshold, Added noise amplitude | As in [Experiment 53](exp53-softcast-video-over-ofdm.md)                                                                                                      |

## Procedure

### Part A: The call

1.  Connect the radios as before and a USB camera to the transmitting PC. Run `SEMCALL_RX.grc` and `SEMCALL_TX.grc` at 866 MHz with normal protection, 15 frames per second and a keyframe every 10 s. Adjust the coarse frequency correction until the offset is near 0.

2.  Sit in front of the camera. When the first keyframe has arrived, turn your head, nod, open and close your mouth and eyes, raise your eyebrows, and watch the receiver. Which movements are reproduced well, and which badly?

3.  Put a hand in front of your face, or let a second person into the picture. What does the receiver show? Press **Send keyframe now** and look again.

4.  Note the bytes per frame and the JPEG size from the TX status line, and compute both bit rates.

### Part B: Lower the SNR

1.  Raise the **Added noise amplitude** on the receiver step by step, with normal and with strong protection. At each step press **Send keyframe now** and note whether the keyframe arrives, and whether the face still moves. Fill in Table 54.3.

2.  Repeat with the flowgraphs of [Experiment 27](exp27-live-video-streaming-over-ofdm.md) at the same noise amplitudes.

**Table 55.3: Your measurements**

| **Noise ampl.** | **SNR (dB)** | **Normal: face moves? keyframe?** | **Strong: face moves? keyframe?** | **JPEG video (Exp. 27)** | **Remarks** |
|:----------------|:-------------|:----------------------------------|:----------------------------------|:-------------------------|:------------|
| 0               |              |                                   |                                   |                          |             |
|                 |              |                                   |                                   |                          |             |
|                 |              |                                   |                                   |                          |             |
|                 |              |                                   |                                   |                          |             |

## Conclusion

A semantic video call sends one picture of the caller and then only how the face moves: 154 landmarks of 2 bytes each per frame, protected by repeating every bit 4 or 8 times. The receiver moves the face in the keyframe to follow them by a piecewise-affine warp over a Delaunay triangulation. In simulation the call needed about 40 times less bit rate than JPEG video and worked 6–12 dB lower, with the face moving correctly but only as well as a warp of one picture can show it.
