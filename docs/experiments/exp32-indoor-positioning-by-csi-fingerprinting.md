# Experiment 32: Indoor Positioning by CSI Fingerprinting

!!! info "From the book"
    Part VIII, Radar and Wireless Sensing. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To locate a receiver indoors, where satellite positioning does not reach, from the radio channel itself: to record the channel state information (CSI) from several fixed transmitters (anchors) at known spots of a room, and to find later where the receiver is by comparing what it measures with these fingerprints; and to find out what makes fingerprints tell places apart, and what makes them fail: the number of anchors, the bandwidth, small movements of the receiver and changes in the room.

## What you will learn

-   What a radio fingerprint of a place is, and how a receiver measures the CSI of several transmitters at once

-   How k nearest neighbours turns a database of fingerprints into a position

-   Why the fingerprint changes completely within a few centimetres at 866 MHz (small-scale fading), and what that means for a survey

-   Why more anchors help, why more bandwidth turns the received level into a real CSI fingerprint, and why Wi-Fi fingerprinting works better than this narrowband link

-   How people moving in a room spoil fingerprints recorded when it was empty

**Hardware:** the Deep Radio<sup>®</sup> Receiver and one to four transmitters as anchors (or the transmitters of neighbouring benches), placed near the corners of a room; or nothing for the simulation. **Software:** YESDR Studio with the flowgraphs `POS_TX.grc`, `POS_RX.grc` and `POS_SIM.grc`, and the script `positioning.py`. Use only 865–867 MHz and a low TX gain.

## The flowgraphs

### Anchor: POS_TX

The **Positioning Anchor (Sounder)**, an Embedded Python block, repeats the 512 samples of the sounder of the chosen **Anchor number** at 2 MS/s into the **Deep Radio<sup>®</sup> Sink**. Run one copy on every transmitter, each with its own number, at the same centre frequency.

### Receiver: POS_RX

**Deep Radio<sup>®</sup> Source** (1.92 MS/s) and a **Rational Resampler** (25/24, to 2 MS/s) feed the **CSI Fingerprint Locator**, an Embedded Python block. Every 0.13 s it measures a fingerprint (Equation 32.2) and then, depending on the **Mode**:

-   **Record fingerprints here:** adds the fingerprint, with the place **This spot: x, y** in metres, as a line of the CSV file named in **Fingerprint file**;

-   **Locate:** compares it with all recorded fingerprints (k nearest neighbours, **k**; **Fingerprint**: all 64 tones of each anchor, or one level per anchor) and shows the estimate.

The displays show the fingerprint (the 64 tones of anchors 1 to 4 side by side), a map of the room (a constellation display: recorded spots in blue, the last 16 estimates in red), the status of every anchor (level and frequency offset), the estimate with the nearest spot, and the spectrum with the four slots. The RX gain must stay the same for the survey and for locating: the levels are the fingerprint. In short, the measurement:

```python
Y = fft(x * hann)                          # 262144 samples: 7.6 Hz per bin
for a in anchors:
    lines = (slot[a] + tone_numbers) * 512 # the comb: one line per tone
    r = argmax(sum(P[lines + r] for r in offsets))   # frequency offset
    t = best_match_of_zadoff_chu_phases(Y[lines + r]) # which line is tone 0
    fp[a] = 10 * log10(power(Y, lines + r + 512 * t) / known_power)
place = knn(fp, database, k)               # Equations 32.3 and 32.4
```

### Simulation: POS_SIM

The **Positioning Room Simulator** replaces the radios: an 8 m × 6 m room (Figure 32.1a) with four anchors near the corners, reflecting walls, 14 pieces of furniture and up to 3 people walking about; the channels of Equation (32.1) for every anchor at the receiver’s place, each anchor with its own frequency offset, and noise. The **Receiver** can stand at (x, y), survey the 35 spots of a 1 m grid by itself (10 fingerprints, 1.3 s, at each), visit surveyed spots in turn, or walk a loop. The simulator sends the true place to the locator, which labels the survey with it and shows the error.

### Offline: positioning.py

`python3 positioning.py evaluate fingerprints.csv` takes, for every spot, the first 70 % of its recordings as the survey and the rest as tests, and prints how often the right spot is found and the error, with all tones and with one level per anchor, for k = 1 and k = 3. `python3 positioning.py study` runs the simulation study of this chapter in about 15 s.

**Table 32.2: Flowgraphs and controls**

| **Flowgraph, file or control**       | **What it does**                                                                         |
|:-------------------------------------|:-----------------------------------------------------------------------------------------|
| `POS_TX.grc`                         | Sounder of one anchor, Deep Radio<sup>®</sup> Sink, spectrum, status                        |
| `POS_RX.grc`                         | Deep Radio<sup>®</sup> Receiver, Rational Resampler, CSI Fingerprint Locator, fingerprint, map, status, location |
| `POS_SIM.grc`                        | Room simulator and the same locator; no radios                                           |
| `positioning.py`                     | Evaluation of a fingerprint file; the simulation study                                   |
| Anchor number                        | Slot and code of this transmitter (1–4); every anchor its own                            |
| Mode                                 | Locate, or Record fingerprints at this spot                                              |
| This spot: x, y                      | Where the receiver stands while recording (m)                                            |
| k, Fingerprint                       | Neighbours used; all 64 tones of each anchor (CSI) or one level per anchor (RSS)         |
| Fingerprint file                     | CSV file in the flowgraph folder (one per room and setup)                                |
| Receiver, anchors, people, SNR (SIM) | Where the receiver is; how many anchors and people; noise                                |

## Procedure

### Part A: In the simulation

1.  Run `POS_SIM.grc`. Look at the fingerprint while you move the receiver with **Stand at x, y** in steps of 5 cm. How much does it change?

2.  Set **Receiver** to Survey and **Mode** to Record. Wait until all 35 spots are done (about 50 s; the status shows the spot being recorded). Set Mode back to Locate.

3.  Set **Receiver** to Visit: how often is the estimate the right spot? Then Walk a loop: what is the median error? Stand on a spot, then 0.1, 0.2 and 0.3 m beside it.

4.  Repeat the visits with 1, 2 and 3 anchors, with one level per anchor instead of all tones, and with k = 3. Then with 1, 2 and 3 people walking.

5.  Close the flowgraph and run `python3 positioning.py evaluate fingerprints_sim.csv`.

### Part B: With the radios

1.  Place the anchors near the corners of the room, 1–2 m high, each running `POS_TX.grc` with its own number at 866 MHz and a low gain. Run `POS_RX.grc` on a laptop with the Deep Radio<sup>®</sup> Receiver. All anchors should be heard (the status shows their levels and frequency offsets); fix the RX gain so that the strongest stays below overload.

2.  Mark 9–16 spots on the floor 1 m apart with tape and measure their x, y. At every spot: put the receiver on the mark (always the same way round), enter x, y, record for 5 s (about 40 fingerprints), stop.

3.  Locate: put the receiver back on the marks in any order and note the estimates. Then 10, 20 and 50 cm beside a mark.

4.  Switch off one anchor at a time and repeat a few spots. Let people walk about. Come back the next day.

5.  Run `python3 positioning.py evaluate fingerprints.csv` and fill in Table 32.3.

**Table 32.3: Your results**

| **Condition**                 | **Right spot (%)** | **Median error (m)** | **Remarks** |
|:------------------------------|:-------------------|:---------------------|:------------|
| On the marks, all anchors     |                    |                      |             |
| On the marks, one anchor less |                    |                      |             |
| 10 cm beside the marks        |                    |                      |             |
| 50 cm beside the marks        |                    |                      |             |
| People walking                |                    |                      |             |
| The next day                  |                    |                      |             |

## Conclusion

A fingerprint is what a receiver measures at a place: here the power of the channels from up to four anchors on 64 frequencies each, measured at once from their sounders with one long FFT. Recorded at known spots, the fingerprints locate a receiver by k nearest neighbours: put back on one of 35 spots, it was placed on the right one 80 % of the time with four anchors, against 3 % by chance. But at 866 MHz small-scale fading changes the fingerprint completely within about 10 cm, so the method recognises surveyed spots and fails between them (median error 1.2 m), and people walking in the room spoil it. Narrowband CSI is no more than the received level; more anchors, or more bandwidth as in Wi-Fi, make better fingerprints. Fingerprints are cheap, need no geometry and no synchronised clocks; methods that measure time of flight, such as UWB, measure distance instead.
