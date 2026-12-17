# Experiment 9: Spectrogram Art: Writing Text on the Waterfall

!!! info "From the book"
    Part III, Signal Fundamentals. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To write text into the radio spectrum: to build a transmitter whose signal, seen on the waterfall of a receiver, spells out a message, and to use it to understand how a waterfall is made, how a signal is synthesised from its short-time spectrum, and what an overdriven transmitter or receiver does to a signal of many tones.

## What you will learn

-   How a waterfall display is built from successive FFTs, and how its frequency and time resolution follow from the FFT size and the update time

-   How to synthesise a signal with a chosen short-time spectrum: inverse FFTs with overlap-add and continuous phase

-   How the size of the text on the screen follows from the bandwidth of each pixel and the time of each row

-   Why the order in which the rows are sent depends on which way the waterfall scrolls

-   What intermodulation is, and why a signal made of hundreds of tones shows it at once when an amplifier is driven too hard

**Hardware:** the Deep Radio<sup>®</sup> Transmitter (HackRF) and Receiver (RTL-SDR) with antennas at 865–867 MHz at low power, or a cable with a 30–40 dB attenuator. **Software:** YESDR Studio with the Deep Radio<sup>®</sup> blocks, Pillow (for drawing the text), and the flowgraphs `WFTEXT_TX.grc` and `WFTEXT_RX.grc`. The Deep Radio<sup>®</sup> app can also show the text on its waterfall.

## The flowgraphs

### Transmitter: WFTEXT_TX

The **Waterfall Text Sender**, an Embedded Python block, draws the text typed in the **Text** box (a **QT GUI Message Edit Box** connected to its `text` port) with Pillow, turns each row into the amplitudes of the 4096 tones, and produces the signal one hop at a time. A **Multiply Const** (0.7) sets the level for the **Deep Radio<sup>®</sup> Sink** (HackRF, 2 MS/s, TX VGA gain slider), and a **QT GUI Frequency Sink** shows the transmitted spectrum. The `image` port shows the text picture in the **Image Viewer** window with the row on the air in red, and the `info` port writes the size of the text in pixels and kHz, its position, the time per pass and the number of passes sent.

```python
def _next_frame(self):                       # one hop of 2048 samples (1 ms)
    if self.row_left <= 0:                   # next pixel row (or the gap, or again)
        self.amp = self.plan[self.pos] * self.a_tone
        self.pos += 1
        self.row_left = round(self._row_ms * 1e-3 * FS / HOP)
    self.row_left -= 1
    X = self.amp * self.ph                   # wanted spectrum, phase of every tone
    self.ph *= self.adv                      # advance each phase by 2*pi*k*HOP/NFFT
    x = np.fft.ifft(X) * NFFT * WIN          # Hann-windowed piece of 4096 samples
    y = self.tail + x[:HOP]                  # overlap-add with the previous piece
    self.tail = x[HOP:].copy()
    return y.astype(np.complex64)
```

### Receiver: WFTEXT_RX

The receiver is the simplest of the book: the **Deep Radio<sup>®</sup> Source** (RTL-SDR) at 2.048 MS/s feeds a **QT GUI Waterfall Sink** (FFT size 2048, update time 0.03 s, Blackman–Harris window) and a **QT GUI Frequency Sink**. Two sliders set the colour scale of the waterfall: the level below which it is dark and the level above which it is bright.

**Table 9.1: Flowgraphs and controls**

| **Flowgraph or control**            | **What it does**                                                                                                                            |
|:------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------|
| `WFTEXT_TX.grc`                     | Waterfall Text Sender, Image Viewer (text picture, row on the air in red), Deep Radio<sup>®</sup> Sink (HackRF), transmitted spectrum                   |
| Text                                | The message; `|` starts a new line, long lines are wrapped to fit the band. Press Enter                                                     |
| Letter width                        | Bandwidth of one pixel column: 3, 5 or 8 kHz (8 kHz for the coarser waterfall of the Deep Radio<sup>®</sup> app)                                        |
| Letter height                       | Height of the letters in pixel rows: 12, 16 or 24                                                                                           |
| Time per pixel row                  | 10–200 ms; longer rows make taller letters on the screen (Equation 9.4)                                                                     |
| Text centre                         | Offset of the text from the centre frequency, −500 to +500 kHz (default +400 kHz, away from the DC spike)                                   |
| Repeat                              | Send the text again and again, with a gap, or once                                                                                          |
| Receiver waterfall                  | Order of the rows: YESDR Studio (newest line at the bottom: top row first) or the Deep Radio<sup>®</sup> app (newest line at the top: bottom row first) |
| Transmit                            | On, or Off to pause                                                                                                                         |
| `WFTEXT_RX.grc`                     | RTL-SDR at 2.048 MS/s, waterfall and spectrum                                                                                               |
| Waterfall: dark below, bright above | Colour scale of the waterfall in dB; raise the first until the noise is dark                                                                |

## Procedure

### Part A: First text

1.  Connect the transmitter and the receiver with a cable and a 30–40 dB attenuator, or place the antennas 2–3 m apart. Run `WFTEXT_TX.grc` and `WFTEXT_RX.grc` at 866 MHz, with a low TX VGA gain (20 dB) and an RX gain of about 20 dB.

2.  Type your name in the **Text** box and press Enter. Adjust the two colour sliders of the waterfall until the noise is dark and the letters are bright.

3.  If the text is upside down, set **Receiver waterfall** to the other setting. Explain why this fixes it.

### Part B: The size of the text

1.  Read from the status line the width of the text in pixels and in kHz. Measure the width on the receiver’s waterfall and compare it with Equation (9.4).

2.  Change the **Letter width** to 3 and 8 kHz and the **Time per pixel row** to 20 and 150 ms. How do the width and height of the letters change? At which settings do the letters become hard to read, and why (Equation 9.1 and the update time)?

3.  Type a long sentence. How many characters fit in one line at each letter width?

### Part C: Overdrive

1.  With the text on the screen, raise the RX gain step by step to the maximum. Note the gain at which a coloured band appears behind the letters (Table 9.2).

2.  Set the RX gain back, and raise the TX VGA gain step by step instead. Note when the band appears.

3.  Which of the two radios is overdriven first in your setup? Use Figure 9.1d to explain the band.

### Part D: The phone

1.  Open the Deep Radio<sup>®</sup> app with the RTL-SDR on the phone at the same frequency. Set **Receiver waterfall** to the Deep Radio<sup>®</sup> app and **Letter width** to 8 kHz. Can you read the text on the phone?

**Table 9.2: Your observations**

| **Setting**                           | **Width (kHz)** | **Height (s)** | **Readable?** |
|:--------------------------------------|:----------------|:---------------|:--------------|
| 5 kHz, 60 ms, 16 px                   |                 |                |               |
| 3 kHz, 60 ms, 16 px                   |                 |                |               |
| 8 kHz, 20 ms, 16 px                   |                 |                |               |
| RX gain at which the band appears     |                 |                |               |
| TX VGA gain at which the band appears |                 |                |               |

## Conclusion

A waterfall is a short-time Fourier transform drawn as a picture, and a signal can be designed to draw any picture on it. Each pixel column becomes a band of tones and each pixel row a slice of time; inverse FFTs with overlap-add and continuous phase produce clean tones that switch smoothly between rows. The size of the text follows from the bandwidth per column and the time per row, its orientation from the direction in which the waterfall scrolls. Because the signal is made of hundreds of tones at once, an overdriven amplifier shows up at once as intermodulation behind the letters, which makes this experiment a practical check of the gain settings of any link.
