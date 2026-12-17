# Experiment 1: Your First Flowgraph: From a Test Tone to a Live FM Band

!!! info "From the book"
    Part II, Introduction to YESDR Studio. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To build and run a first flowgraph in YESDR Studio: to generate a test tone, view it in the time and frequency domains, and see how the sample rate, the Throttle block and the signal type shape what is displayed; then to replace the test source with the Deep Radio<sup>®</sup> Source and view the live FM broadcast band as a spectrum and a waterfall.

## What you will learn

-   What a flowgraph is: sources, processing blocks and sinks joined by streams of samples

-   How the Options block, variables and QT GUI controls set up a flowgraph and let you change it while it runs

-   What the sample rate means, and why a flowgraph without a radio needs a Throttle block, while one with a radio must not have one

-   How a complex tone differs from a real one, and what happens to a tone above half the sample rate (aliasing)

-   How to receive a live band with the Deep Radio<sup>®</sup> Source and read its spectrum and waterfall

**Hardware:** the Deep Radio<sup>®</sup> Receiver with an antenna for the FM band (Parts C and D only; Parts A and B need no radio). **Software:** YESDR Studio.

## Procedure



### Part A: A test tone

![Flowgraph of Part A: a test tone shown in time and frequency](images/exp01-fig1.webp)

*Figure 1.1: Flowgraph of Part A: a test tone shown in time and frequency*

1.  Start YESDR Studio and choose **File → New → QT GUI**. Save the flowgraph as `first_flowgraph.grc`.

2.  Double-click the **Options** block. Set **ID** to `first_flowgraph`, **Title** to *Experiment 1: First flowgraph* and check that **Generate Options** is *QT GUI*.

3.  Double-click the `samp_rate` variable and set its value to 48000.

4.  Add a **QT GUI Range** (search for it with Ctrl+F in the block library and drag it onto the canvas). Set **ID** to `freq`, **Label** to *Tone frequency (Hz)*, **Default Value** 1000, **Start** −24000, **Stop** 24000 and **Step** 100.

5.  Add a **Signal Source**: **Output Type** *Complex*, **Sample Rate** `samp_rate`, **Waveform** *Cosine*, **Frequency** `freq`, **Amplitude** 1.

6.  Add a **Throttle** with **Sample Rate** `samp_rate`.

7.  Add a **QT GUI Time Sink**: **Number of Points** 256, **Sample Rate** `samp_rate`, **Autoscale** *No*, **Y min** −1.2 and **Y max** 1.2.

8.  Add a **QT GUI Frequency Sink**: **FFT Size** 1024, **Center Frequency** 0, **Bandwidth** `samp_rate`.

9.  Connect the blocks as in Figure 1.1: click an output port, then an input port. The Throttle output feeds both sinks.

10. Press **Run** (F6). Record what the two displays show in Table 1.1.

### Part B: Exploring the signal

1.  **Frequency.** Move the slider to 2000, 5000 and −5000 Hz. Watch the peak in the frequency display and count the samples per cycle in the time display (Equation 1.1). Note which of I and Q leads for positive and for negative frequencies.

2.  **Real tone.** Stop the flowgraph. Set the **Output Type** of the Signal Source, the **Type** of the Throttle and the **Type** of both sinks to *Float*. Run it again with *f*~0~ = 5000 Hz and compare the spectrum with that of the complex tone (Equation 1.3). Return all four blocks to *Complex*.

3.  **Aliasing.** Change the **Start** and **Stop** of the slider to −60000 and 60000. Run the flowgraph and set the slider to 20000, 30000, 47000 and 50000 Hz. Note where each tone appears and compare with Equation (1.4).

4.  **Without the Throttle.** Stop the flowgraph, select the Throttle and press **B** to bypass it. Open a terminal and run `top`, then run the flowgraph. Note the processor load of the Python process and how the displays behave. Stop the flowgraph and press **E** to enable the Throttle again.

**Table 1.1: Observations with the test tone**

| **Setting**       | **Expected**                             | **Observed** |
|:------------------|:-----------------------------------------|:-------------|
| Complex, 1000 Hz  | One peak at +1 kHz; 48 samples per cycle |              |
| Complex, −5000 Hz | One peak at −5 kHz; Q sign reversed      |              |
| Float, 5000 Hz    | Two peaks, at ±5 kHz                     |              |
| Complex, 30000 Hz | Peak at −18 kHz                          |              |
| Complex, 47000 Hz | Peak at −1 kHz                           |              |
| No Throttle       | One core fully loaded                    |              |

### Part C: The live FM band

![Flowgraph of Part C: the live FM band from the Deep Radio<sup>®</sup> Source](images/exp01-fig2.webp)

*Figure 1.2: Flowgraph of Part C: the live FM band from the Deep Radio<sup>®</sup> Source*

1.  Connect the FM antenna to the Deep Radio<sup>®</sup> Receiver. Save the flowgraph under a new name, `first_radio.grc`, and set its **ID** to `first_radio`.

2.  Delete the Signal Source, the Throttle, the Time Sink and the `freq` slider. A radio paces the flowgraph by itself, so there is no Throttle from now on.

3.  Set `samp_rate` to 2.4e6, the highest sample rate of the Deep Radio<sup>®</sup> Receiver.

4.  Add a **QT GUI Range** with **ID** `center_freq`, **Label** *Centre frequency (Hz)*, **Start** 88e6, **Stop** 108e6, **Step** 100e3 and **Default Value** 98.3e6. Add a second one with **ID** `gain`, from 0 to the maximum gain of the Deep Radio<sup>®</sup> Source, default 30.

5.  Add the **Deep Radio<sup>®</sup> Source** from the **\[Deep Radio<sup>®</sup>\]** category and set **Sample Rate** to `samp_rate`, **Center Frequency** to `center_freq` and **Gain** to `gain`.

6.  In the Frequency Sink, set **FFT Size** to 4096, **Center Frequency** to `center_freq`, **Bandwidth** to `samp_rate` and **Average** to 0.2, so that the axis shows the real radio frequency. Add a **QT GUI Waterfall Sink** with the same **Center Frequency** and **Bandwidth**.

7.  Connect the Deep Radio<sup>®</sup> Source to both sinks (Figure 1.2) and run the flowgraph.

### Part D: Reading the band

1.  Move the centre frequency across the band in steps of about 2 MHz. Each view is 2.4 MHz wide. For each station you find, note its frequency, its level above the noise floor and its width in Table 1.2.

2.  Choose a strong station and change the gain from 0 to the maximum. Note the gain at which the station first stands clearly above the noise, and whether, at high gain, the noise floor rises or new peaks appear across the band (overload).

3.  Enable **Max Hold** in the control panel of the Frequency Sink for a few seconds, then disable it, and compare the two traces of a station.

4.  Find a quiet part of the band and look for the narrow spike that most SDRs show at the exact tuned frequency (the DC spike). The Deep Radio<sup>®</sup> Source tunes 250 kHz off-centre and shifts the signal back in software, so the spike appears 250 kHz away from the centre of the display instead of on it.

**Table 1.2: FM stations received**

| **Frequency (MHz)** | **Level above noise (dB)** | **Width (kHz)** | **Station name (if known)** |
|:--------------------|:---------------------------|:----------------|:----------------------------|
|                     |                            |                 |                             |
|                     |                            |                 |                             |
|                     |                            |                 |                             |
|                     |                            |                 |                             |

## Conclusion

A flowgraph joins sources, processing blocks and sinks through typed streams of samples, and variables and GUI controls set its parameters while it runs. The sample rate fixes the range of frequencies that can be represented, from −*f*~s~/2 to +*f*~s~/2, and tones outside it are aliased back into it. A complex signal has a one-sided spectrum and a real one a two-sided spectrum. A software-only flowgraph needs a Throttle to run at the sample rate, while a radio sets the pace by itself. Replacing the test source with the Deep Radio<sup>®</sup> Source turned the same displays into a live view of the FM band, the starting point for the experiments that follow.
