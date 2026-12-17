# Experiment 53: Task-Oriented Video: Sending Detections, Not Pixels

!!! info "From the book"
    Part XV, Semantic Communications. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To send, instead of the video, only what a receiver needs for its task: a detector at the transmitter finds moving objects, faces, people or twenty classes of objects in every frame, and only the class, confidence and box of each object are sent, in small, strongly protected packets. The receiver draws the scene as understood over an occasional background picture. The experiment compares how many bytes and how much SNR this needs with the pixel-based video links of Experiments [26](exp26-live-video-streaming-over-ofdm.md) and [52](exp52-softcast-video-over-ofdm.md).

## What you will learn

-   What task-oriented (or goal-oriented) communication is, and how it differs from sending pixels or analog values

-   How a detection is described in 6 bytes, and how many bytes per frame a scene needs

-   How the moving-object, face, people and MobileNet-SSD detectors of OpenCV work, in outline

-   Why a few bytes can be protected far more strongly than a picture, and how much SNR that saves

-   What is lost: everything the detector does not report, and every mistake it makes

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver, with antennas at 865–867 MHz at low power, or a cable with a 30–40 dB attenuator; a USB camera on the transmitting PC is recommended. **Software:** YESDR Studio with the Deep Radio<sup>®</sup> blocks, numpy and Pillow, OpenCV (`sudo apt install python3-opencv opencv-data`), yt-dlp for YouTube, and the flowgraphs `TASKV_TX.grc` and `TASKV_RX.grc`. Optionally the two MobileNet-SSD files (below). Do Experiments [26](exp26-live-video-streaming-over-ofdm.md) and [52](exp52-softcast-video-over-ofdm.md) first. [Experiment 57](exp57-task-oriented-communication-digit-recognition.md) returns to task-oriented communication with an encoder learned for the task.

## The flowgraphs

### Transmitter: TASKV_TX

The **Task-Oriented Video Sender** has three threads. The capture thread reads the source typed in the **Video source** box as in [Experiment 26](exp26-live-video-streaming-over-ofdm.md) (Table 26.2); an empty box gives a test scene with a still background, a bouncing ball, a car driving across and a person walking to and fro. The processing thread takes the newest frame up to **Detections per second** times a second, runs the chosen **Detector**, and queues the detection packets, **Copies** times. Every few seconds (**Background picture**) it also compresses a 160- or 320-pixel picture to JPEG at quality 40 and queues its packets; with the moving-object detector this is the learned background without the moving objects. The block’s `work` function sends one packet per 1 ms slot, detection packets first and background packets only when no detection packet is waiting, and silence otherwise. The **Image Viewer** shows the frame with the detections, and the status line the number of objects, the bytes per frame and, for comparison, what a 320 × 240 JPEG of the same frame would need.

```python
dets = det(img)                       # [(class, confidence, x0, y0, x1, y1), ...]
self.frame = (self.frame + 1) % 65536
raws = L.det_packets(self.frame, det.kind, w, h, dets)     # 27 bytes, 3 objects each
pk = [L.coded_packet(r, L.DET_REP) for r in raws]          # every bit 8 times
with self._lock:
    for _ in range(self._copies):
        self._hi += pk                # sent before any background packet
if self._key_interval > 0 and now - t_key >= self._key_interval and not self._lo:
    bgi = det.background()            # the scene without the moving objects
    jpeg = L.encode_jpeg(small_copy_of(bgi if bgi is not None else img), 40)
    self._lo += [L.coded_packet(r, 1) for r in L.key_packets(self.kid, jpeg)]
```

### Receiver: TASKV_RX

The front end is that of Experiments [24](exp24-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md) to [26](exp26-live-video-streaming-over-ofdm.md) and [52](exp52-softcast-video-over-ofdm.md) (DC blocker, coarse frequency correction, resampler to 2 MS/s, optional added noise), and packets are found by the normalised preamble correlation of [Experiment 52](exp52-softcast-video-over-ofdm.md). The **Task-Oriented Video Receiver** decodes each packet as a detection packet (Equation 53.2) or, failing that, as a background packet, and checks the CRC. A detection frame is complete when all its parts have arrived, from either copy; the receiver then draws its boxes, labels and confidences over the last background picture. If no detection arrives for a second, it says *NO DATA* and draws no boxes, so that old detections are never shown as current. The status gives the detection frames per second, frames received and lost, the objects now, the age of the background picture, the packet counts, the SNR measured from the QPSK points and the frequency offset.

**Table 53.2: Flowgraphs and controls**

| **Flowgraph or control**                                                | **What it does**                                                                                                                        |
|:------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------|
| `TASKV_TX.grc`                                                          | Task-Oriented Video Sender, Image Viewer (frame with detections), Deep Radio<sup>®</sup> Sink, transmitted spectrum                        |
| Video source                                                            | As in [Experiment 26](exp26-live-video-streaming-over-ofdm.md); empty for the test scene                                                                                           |
| Detector                                                                | Moving objects, faces, people or 20 object classes (MobileNet-SSD)                                                                      |
| Copies                                                                  | Each detection packet sent 1, 2 or 3 times                                                                                              |
| Background picture, Background size                                     | Every 2, 5 or 10 s, or off; 160 or 320 pixels                                                                                           |
| Detections per second                                                   | 1–25                                                                                                                                    |
| `TASKV_RX.grc`                                                          | Deep Radio<sup>®</sup> Receiver front end, Task-Oriented Video Receiver, Image Viewer (the scene as understood), constellation, \|*H*(*k*)\|, received spectrum |
| Coarse frequency correction, Detection threshold, Added noise amplitude | As in [Experiment 52](exp52-softcast-video-over-ofdm.md)                                                                                                                     |

## Procedure

### Part A: The test scene

1.  Connect the radios as before. Run `TASKV_RX.grc` and `TASKV_TX.grc` at 866 MHz with the test scene, the moving-object detector, 2 copies, a background picture every 5 s and 15 detections per second. Adjust the coarse frequency correction until the offset is near 0.

2.  Compare the TX and RX windows. Which objects are reported, and which are merged or missed? Note the bytes per frame and the JPEG size from the TX status line.

### Part B: A camera and the four detectors

1.  Type `0` in the Video source box. Walk through the picture, sit and wave, hold up objects. Try each detector and note what it reports, how often it is wrong, and how many detections per second the PC manages.

### Part C: Lower the SNR

1.  Raise the **Added noise amplitude** on the receiver step by step. Note the SNR at which the background picture stops arriving, and the SNR at which the detections stop. Fill in Table 52.3.

2.  Repeat with 1 and 3 copies. What does each copy buy?

3.  Repeat Part C with the flowgraphs of [Experiment 26](exp26-live-video-streaming-over-ofdm.md) (320 px, quality 50) and the same noise amplitudes. At which SNR did the JPEG video stop?

**Table 53.3: Your measurements**

| **Noise ampl.** | **SNR (dB)** | **Detection frames lost (%)** | **Background received?** | **JPEG video (Exp. 26)** |
|:----------------|:-------------|:------------------------------|:-------------------------|:-------------------------|
| 0               |              |                               |                          |                          |
|                 |              |                               |                          |                          |
|                 |              |                               |                          |                          |
|                 |              |                               |                          |                          |

## Conclusion

Task-oriented video sends the result of the task instead of the video: a detector at the transmitter reduces each frame to a few objects of 6 bytes, so a frame needs one 27-byte packet instead of thousands of bytes. So few bits can be protected heavily, every bit 8 times and every packet twice, and the detections reached the receiver at 4 dB, where the JPEG video and the background picture need 18 dB. The price is that only what the detector reports, and exactly as it reports it, reaches the receiver.
