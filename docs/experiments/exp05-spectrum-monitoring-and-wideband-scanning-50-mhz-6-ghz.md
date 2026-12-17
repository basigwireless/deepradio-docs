# Experiment 5: Spectrum Monitoring and Wideband Scanning (50 MHz – 6 GHz)

!!! info "From the book"
    Part III, Signal Fundamentals. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To observe the radio spectrum with a software-defined radio, live and over wide ranges: to view bands in detail as a spectrum and waterfall, to measure signal level, signal-to-noise ratio and the receiver’s frequency error, to sweep the spectrum from 50 MHz to 6 GHz by retuning in steps, and to identify the active FM, 2G, 4G, 5G and Wi-Fi bands, using YESDR Studio flowgraphs, with GQRX for listening and for recording IQ samples.

## What you will learn

-   How an SDR receiver turns a band of the radio spectrum into IQ samples, and what limits its dynamic range

-   How the sample rate and FFT size set the width and resolution of a spectrum, and how gain and averaging affect what can be seen

-   How to measure the signal-to-noise ratio and the frequency error of the receiver

-   How a wide frequency range is covered by retuning in steps, and how the sweep is controlled from a flowgraph

-   What max hold, min hold and averaging show, and how to read a waterfall

-   Which frequency bands are used for 2G, 4G and 5G in India, how to recognise GSM, LTE, 5G NR and Wi-Fi signals and FDD and TDD operation, and how to confirm them with a smartphone app

**Hardware:** Deep Radio<sup>®</sup> Receiver (50 MHz – 1.7 GHz, up to 2.4 MS/s) for the bands below 1.7 GHz; the Deep Radio<sup>®</sup> Transmitter unit (its SDR receives from 50 MHz to 6 GHz, at up to 20 MS/s) for the full range up to 6 GHz, or a LimeSDR (up to 3.8 GHz); a wideband antenna. **Software:** YESDR Studio, GQRX, Python 3 with NumPy and Matplotlib. **Optional:** an Android or iOS smartphone.

## Procedure



### Part A: Live band viewing in YESDR Studio

This first flowgraph shows a live spectrum and waterfall around any frequency from 50 MHz to 6 GHz. It is used to look at each band in detail.

![Flowgraph for live band viewing](images/exp05-fig1.webp)

*Figure 5.2: Flowgraph for live band viewing*

1.  Open YESDR Studio and create a new flowgraph. In the **Options** block, set **ID** to `band_viewer` and **Generate Options** to *QT GUI*.

2.  Add the variables as GUI controls: **samp_rate**: a **QT GUI Chooser** with the options 5e6, 10e6 and 20e6 (default 20e6).

    **center_freq**: a **QT GUI Range** from 50e6 to 6e9, step 100e3, default 942.5e6. Its widget lets you drag the slider or type a value.

    **gain**: a **QT GUI Range** from 0 to the maximum gain of the Deep Radio<sup>®</sup> Source, default 30.

3.  Add the **Deep Radio<sup>®</sup> Source** and set **Sample Rate** to `samp_rate`, **Center Frequency** to `center_freq` and **Gain** to `gain`.

4.  Add a **QT GUI Frequency Sink**: FFT Size 4096, Center Frequency `center_freq`, Bandwidth `samp_rate`, Average 0.2. Enable **Max Hold** in its control panel to keep the peaks visible.

5.  Add a **QT GUI Waterfall Sink** with the same Center Frequency and Bandwidth. Connect the output of the Deep Radio<sup>®</sup> Source to both sinks.

6.  Run the flowgraph. Type each centre frequency from the table below, look at the spectrum and waterfall, and fill in the observation table. At 20 MS/s, the highest rate of the Deep Radio<sup>®</sup> Transmitter unit, one view is 20 MHz wide, so bands wider than 20 MHz are viewed in several steps, at the centre frequencies listed.

7.  Start with a moderate gain. If many signals appear at once at every frequency, or the noise floor rises with the gain, the receiver is overloaded by a strong nearby signal: reduce the gain.

**Suggested centre frequencies (downlink)**

| **Band**             | **Centre frequency**             | **Sample rate** | **What to look for**                    |
|:---------------------|:---------------------------------|:----------------|:----------------------------------------|
| FM broadcast         | 98 MHz                           | 20 MS/s         | FM stations (reference)                 |
| 700 MHz (B28/n28)    | 768, 788 and 798 MHz             | 20 MS/s         | 5G NR or BSNL 4G blocks                 |
| 800 MHz (B5)         | 881.5 MHz                        | 20 MS/s         | LTE blocks                              |
| 900 MHz (B8)         | 935 and 952 MHz                  | 20 MS/s         | GSM carriers and LTE blocks             |
| 1800 MHz (B3)        | 1815, 1835, 1855 and 1872 MHz    | 20 MS/s         | GSM carriers and LTE blocks             |
| 2100 MHz (B1)        | 2120, 2140 and 2160 MHz          | 20 MS/s         | LTE blocks                              |
| 2300 MHz (B40)       | 2310 to 2390 MHz in 20 MHz steps | 20 MS/s         | TDD LTE blocks                          |
| 2500 MHz (B41)       | 2545 and 2645 MHz                | 20 MS/s         | TDD LTE blocks                          |
| 3300 MHz (n78)       | 3310 to 3660 MHz in 20 MHz steps | 20 MS/s         | Wide 5G NR blocks                       |
| Wi-Fi 2.4 GHz (WLAN) | 2412, 2437 and 2462 MHz          | 20 MS/s         | Wi-Fi channels 1, 6, 11; Bluetooth dots |

#### With a LimeSDR: LIME_BAND_VIEWER.grc

Parts A, B and C can also be done with a **LimeSDR** (LimeSDR-USB or LimeSDR Mini) in place of the Deep Radio<sup>®</sup> Source, using two ready-made flowgraphs in the `flowgraphs` folder of the course files. Both carry the YESDR Studio banner and use the **LimeSDR Source** block of YESDR Studio (SoapySDR with the LimeSuite driver). The LimeSDR-USB receives from 100 kHz to 3.8 GHz and the LimeSDR Mini from 10 MHz to 3.5 GHz, so the Mini cannot reach the top of the n78 band. The LimeSDR Mini samples at up to 30.72 MS/s; the LimeSDR-USB reaches 56 MS/s or more, but only on a USB 3 port. The block’s analogue filter bandwidth is set equal to the sample rate, and its gain runs from −12 to 61 dB.

This flowgraph replaces the one built by hand in Part A. A **Band preset** chooser tunes straight to the downlink of each Indian band of the table “Mobile bands used in India” (FM, B28, B5, B8, B3, B1, B40, Wi-Fi 2.4 GHz, B41 and three views of n78), and a label shows the band’s allotment; with the preset set to *Manual*, the slider tunes anywhere from 50 MHz to 3.8 GHz. A Frequency Sink (FFT size 4096) and a Waterfall Sink with fixed scales show the band; enable **Max Hold** in the Frequency Sink’s control panel to keep the peaks visible. The sample rate chooser sets the width of the view (5 to 56 MS/s).

1.  Connect the LimeSDR and a wideband antenna, open `LIME_BAND_VIEWER.grc` and run it.

2.  Step through the band presets, at 20 MS/s for the narrower bands and at the highest rate your LimeSDR and USB port allow for the wide ones, and note what you see in each band, as in the steps above. The same viewer can be used for Part B.

3.  If the terminal prints the letter **O** repeatedly, samples are being lost: choose a lower sample rate.

### Part B: Signal level, SNR, frequency error and trace modes

Use the live band viewer of Part A (with the Deep Radio<sup>®</sup> Source, the Deep Radio<sup>®</sup> Receiver or the LimeSDR).

1.  **Gain and SNR.** Tune to a strong FM station. Read the signal peak and the noise floor next to it on the Frequency Sink at three gain settings, calculate the SNR with Equation (5.3), and fill in the observation table. Find the gain that gives the best SNR without overload: when the receiver overloads, the noise floor rises and false copies of strong signals appear.

2.  **Frequency error.** Tune to a station whose frequency you know exactly, such as an FM station or a GSM broadcast carrier, and measure how far its centre appears from that frequency. Calculate the error in ppm with Equation (5.4), enter it in the frequency correction of the SDR block, and check that the station is now centred.

3.  **Resolution.** At 2.4 MS/s, change the FFT size of the Frequency Sink from 1024 to 8192. Calculate the RBW for each (Equation 5.2) and compare how the 200 kHz-wide FM stations and the narrow GSM carriers look.

4.  **Trace modes.** Tune to the 2.4 GHz Wi-Fi band (2437 MHz, at 20 MS/s) and generate traffic on a nearby network, for example by streaming a video on a phone. In the Frequency Sink’s control panel, compare the normal trace with **Max Hold**, then **Min Hold**, then averaging. Which signals remain in min hold? Identify the Wi-Fi channel in use from its centre frequency (channel 1 at 2412 MHz, 6 at 2437 MHz, 11 at 2462 MHz), and watch the bursts in the waterfall.

**Observations**

| **Signal** | **Frequency** | **Mode** | **Gain** | **Peak (dBFS)** | **Noise floor (dBFS)** | **SNR (dB)** | **Bandwidth** |
|:-----------|:--------------|:---------|:---------|:----------------|:-----------------------|:-------------|:--------------|
|            |               |          |          |                 |                        |              |               |
|            |               |          |          |                 |                        |              |               |
|            |               |          |          |                 |                        |              |               |
|            |               |          |          |                 |                        |              |               |

### Part C: Automatic sweep from 50 MHz to 6 GHz

The second flowgraph computes an averaged spectrum and makes it available to a Python script, which retunes the Deep Radio<sup>®</sup> Source step by step and joins the results (Figure 5.3).

![Flowgraph spectrum_sweep.grc used by the sweep script](images/exp05-fig2.webp)

*Figure 5.3: Flowgraph spectrum_sweep.grc used by the sweep script*

#### Building the sweep flowgraph

1.  Create a new flowgraph and save it as `spectrum_sweep.grc`. In the **Options** block, set **ID** to `spectrum_sweep_fg` and **Generate Options** to *No GUI*.

2.  Add five **Variable** blocks: `center_freq` = 1e9, `samp_rate` = 20e6, `gain` = 30, `fft_len` = 1024 and `n_avg` = 100.

3.  Add and connect the blocks of Figure 5.3:

| **Block**           | **Settings**                                                                     | **Purpose**                                              |
|:--------------------|:---------------------------------------------------------------------------------|:---------------------------------------------------------|
| Deep Radio<sup>®</sup> Source   | Sample Rate `samp_rate`, Center Frequency `center_freq`, Gain `gain`             | Complex samples from the SDR                             |
| Stream to Vector    | Num Items `fft_len`                                                              | Groups the samples into blocks of N                      |
| FFT                 | FFT Size `fft_len`, Forward, Window `window.blackmanharris(fft_len)`, Shift: Yes | Spectrum of each block, with 0 Hz in the middle          |
| Complex to Mag\^2   | Vec Length `fft_len`                                                             | Power \|X(k)\|² of each bin                              |
| Integrate           | Type float, Decimation `n_avg`, Vec Length `fft_len`                             | Adds n_avg spectra: one averaged spectrum per n_avg FFTs |
| Probe Signal Vector | ID `probe`, Type float, Vec Length `fft_len`                                     | Holds the latest averaged spectrum for the script        |

1.  Click **Generate** (not Run). YESDR Studio writes `spectrum_sweep_fg.py`, which contains a class `spectrum_sweep_fg`. For every variable, YESDR Studio also creates methods such as `set_center_freq()` and `get_fft_len()`; calling `set_center_freq()` retunes the Deep Radio<sup>®</sup> Source exactly as moving the slider did in Part A.

2.  Save the sweep script below as `sweep_50M_6G.py` in the same folder, and run it:

    ```bash
    $ python3 sweep_50M_6G.py
    ```

#### The sweep script

```python
#!/usr/bin/env python3
# sweep_50M_6G.py - spectrum sweep from 50 MHz to 6 GHz with the Deep Radio Source
import time, csv
import numpy as np
import matplotlib.pyplot as plt
from spectrum_sweep_fg import spectrum_sweep_fg     # generated by YESDR Studio from spectrum_sweep.grc

F_START, F_STOP = 50e6, 6e9        # sweep range (Hz)
FS = 20e6                          # sample rate (S/s), at most 20 MS/s
GAIN = 30                          # receive gain (dB)
KEEP = 0.8                         # fraction of each capture that is used
SETTLE = 0.05                      # wait after each retune (s)
THRESH_DB = 10                     # "occupied" = this far above the noise floor (dB)

BANDS = [('FM', 88, 108), ('B28/n28 700', 758, 803), ('B5 800', 869, 894), ('B8 900', 925, 960),
         ('B3 1800', 1805, 1880), ('B1 2100', 2110, 2170), ('B40 2300 TDD', 2300, 2400),
         ('Wi-Fi 2.4G', 2400, 2483.5), ('B41 2500 TDD', 2496, 2690), ('n78 5G TDD', 3300, 3670),
         ('Wi-Fi 5 GHz', 5150, 5875)]

def band_name(lo, hi):
    names = [n for n, a, b in BANDS if lo < b * 1e6 and hi > a * 1e6]
    return ', '.join(names) if names else '-'

tb = spectrum_sweep_fg()
tb.set_samp_rate(FS)
tb.set_gain(GAIN)
N, n_avg = tb.get_fft_len(), tb.get_n_avg()
tb.start()

bins = np.arange(N) - N // 2                 # FFT bin numbers, 0 Hz in the middle
use = np.abs(bins) < KEEP * N / 2            # central part of each capture
use[N // 2] = False                          # skip the DC bin (DC spike)
step = KEEP * FS
freqs, levels, above = [], [], []
for fc in np.arange(F_START + step / 2, F_STOP + step / 2, step):
    tb.set_center_freq(fc)                   # retune the Deep Radio Source
    time.sleep(SETTLE)                       # let it settle and the average refresh
    p = np.array(tb.probe.level()) / (n_avg * N * N)    # averaged |X(k)|^2
    p_db = 10 * np.log10(p[use] + 1e-20)
    freqs.append(fc + bins[use] * FS / N)    # Equation (5.2): bin k at fc + k fs/N
    levels.append(p_db)
    above.append(p_db - np.percentile(p_db, 10))   # level above this capture's floor
tb.stop()
tb.wait()

f, P, S = np.concatenate(freqs), np.concatenate(levels), np.concatenate(above)
m = f <= F_STOP
f, P, S = f[m], P[m], S[m]

with open('sweep.csv', 'w', newline='') as fh:          # save the whole sweep
    csv.writer(fh).writerows([('freq_hz', 'level_db')] + list(zip(f, P)))

busy = S > THRESH_DB                                     # occupied bins
edges = np.flatnonzero(np.diff(np.r_[0, busy.astype(int), 0]))
print('Occupied frequency ranges:')
for a, b in zip(edges[::2], edges[1::2]):
    lo, hi = f[a], f[b - 1]
    if hi - lo >= 150e3:                                 # ignore single-bin spikes
        print(f'{lo/1e6:9.2f} - {hi/1e6:9.2f} MHz ({(hi-lo)/1e6:6.2f} MHz)  {band_name(lo, hi)}')

plt.figure(figsize=(14, 5))
plt.plot(f / 1e6, P, lw=0.6)
for name, a, b in BANDS:
    plt.axvspan(a, b, color='orange', alpha=0.12)
    plt.text((a + b) / 2, P.max(), name, rotation=90, ha='center', va='top', fontsize=8)
plt.xlabel('Frequency (MHz)'); plt.ylabel('Relative level (dB)'); plt.grid(alpha=0.3)
plt.title(f'Sweep {F_START/1e6:.0f} MHz - {F_STOP/1e9:.1f} GHz, fs = {FS/1e6:.0f} MS/s, gain {GAIN} dB')
plt.tight_layout(); plt.savefig('sweep.png', dpi=150); plt.show()
```

#### How the script works

1.  **Settings.** The sweep range, sample rate, gain, the kept fraction of each capture, the settling time and the detection threshold are set at the top. `BANDS` lists the Indian downlink and TDD bands (in MHz) used to label the results.

2.  **Starting the flowgraph.** The script creates the flowgraph object, sets the sample rate and gain with the generated `set_` methods, reads the FFT size and number of averages with the `get_` methods, and starts the flowgraph. From then on, samples flow continuously through the FFT and averaging blocks.

3.  **Choosing the bins.** `bins` numbers the FFT outputs from −*N*/2 to *N*/2 − 1. The mask `use` keeps the central 80% and drops the DC bin.

4.  **The sweep loop.** For each centre frequency, spaced 0.8 *f*~s~ apart (Equation 5.5), the script retunes the source, waits 50 ms so that the samples in the flowgraph come from the new frequency, and reads the latest averaged spectrum from the probe. Dividing by *n*~avg~ *N*^2^ turns the sum into an average power per bin, which is converted to decibels. The frequency of every kept bin is *f*~c~ + *k f*~s~/*N*.

5.  **Noise floor.** The 10th percentile of each capture’s levels is used as its noise floor, so a bin counts as occupied when it is more than `THRESH_DB` above it. This adapts to the gain changing across the range. A capture that is entirely filled by one wide signal (for example a 100 MHz n78 carrier) has no free bins, so its floor is overestimated; check such bands in Part A.

6.  **Results.** All captures are joined, saved to `sweep.csv`, and neighbouring occupied bins are merged into frequency ranges, which are printed together with the matching Indian band. Finally the spectrum is plotted with the bands shaded and saved as `sweep.png`.

**Notes.** If the terminal shows the letter **O** repeatedly, samples are being lost (overflow) because the computer or the USB connection cannot keep up with 20 MS/s: reduce `FS` to 10e6. The levels are relative (dB with respect to the ADC full scale) and depend on the gain and the antenna; most small telescopic antennas work well up to about 1 GHz and poorly at 3.5 GHz, so use a wideband antenna for the upper bands.

#### With a LimeSDR: LIME_SWEEP.grc, the whole sweep inside the flowgraph

This flowgraph does the work of the sweep script without a separate program. The LimeSDR samples pass through **Stream to Vector**, **FFT** (size `fft_len` = 1024, Blackman–Harris window, shifted), **Complex to Mag\^2** and **Integrate** (`n_avg` = 100), as in Figure 4.3. The averaged spectra go to the **Sweep Controller**, an Embedded Python block that does what the sweep script does:

1.  it retunes the LimeSDR by sending a message {`’freq’`: *f*~c~} to the source’s **cmd** message port;

2.  it throws away the spectra already waiting and those of the next `settle` seconds (50 ms), which may still hold samples from before the retune;

3.  it keeps the central 80 % of the next spectrum, without the bins around DC, and moves on by 0.8 *f*~s~ (Equation 5.5);

4.  after the last step it prints the occupied frequency ranges, with the Indian band of each, in the terminal, and writes `sweep.csv`.

A bin counts as occupied when it is more than the chosen threshold (10 dB) above the noise floor. The floor is taken as the lowest 10th percentile of the capture and of its three neighbours on each side, so that a capture completely filled by one wide signal, such as a 100 MHz n78 carrier, is still measured against the real noise floor. A Vector Sink shows the joined spectrum from the start to the stop frequency, building up step by step as the sweep goes on, together with the detection threshold; a Number Sink shows the current centre frequency, the progress of the sweep and the duration of the last sweep, and a Frequency Sink shows the current capture. With the Sweep Controller connected to a simulated radio, a test spectrum containing an FM station, a GSM carrier, LTE blocks of 9 and 18 MHz and a 100 MHz 5G block was swept in 235 steps at 20 MS/s and 153 steps at 30.72 MS/s, and every signal was reported in the right band with its correct width, including the whole 100 MHz block.

1.  Open `LIME_SWEEP.grc` and run it. Set the sample rate (20 MS/s is safe on any LimeSDR and USB port) and the gain.

2.  Watch the joined spectrum build up. A full sweep from 50 MHz to 3.8 GHz takes about 235 steps at 20 MS/s; with the 50 ms settling time this is about 15 s (Equation 5.6).

3.  When a sweep finishes, read the list of occupied ranges in the terminal and compare it with Figure 5.6 and the band table. The next sweep starts at once; `sweep.csv` always holds the last complete sweep.

4.  To look at one band more closely, set the sweep start and stop around it, for example 1800 to 1900 MHz.

**Controls of the LimeSDR flowgraphs**

| **Control**                      | **Options / range**                                   | **Meaning**                                                         |
|:---------------------------------|:------------------------------------------------------|:--------------------------------------------------------------------|
| Sample rate (both)               | 5, 10, 20, 30.72, 40, 56 MS/s (20)                    | Width of each capture; 40 and 56 MS/s need a LimeSDR-USB on USB 3.  |
| LimeSDR gain (both)              | −12 to 61 dB (30)                                     | Receive gain; reduce it if the noise floor rises with it.           |
| Band preset (viewer)             | Manual, FM, B28, B5, B8, B3, B1, B40, Wi-Fi, B41, n78 | Tunes to the downlink of the band.                                  |
| Manual centre frequency (viewer) | 50 – 3800 MHz (942.5)                                 | Used when the preset is Manual.                                     |
| Sweep start and stop (sweep)     | 50 – 3800 MHz (50 and 3800)                           | Frequency range of the sweep.                                       |
| Threshold (sweep)                | 3 – 30 dB (10)                                        | How far above the noise floor a bin must be to count as occupied.   |
| Wait after each retune (sweep)   | 0.01 – 0.5 s (0.05)                                   | Settling time; increase it if the edges of the captures look wrong. |

#### Effect of the FFT size and the crop

1.  Sweep 1800 to 1900 MHz with `fft_len` = 256, 1024 and 4096. For each, note the RBW (Equation 5.2), the sweep time, and how well the GSM carriers and the edges of the LTE blocks are resolved.

2.  In the sweep script, change `KEEP` from 0.8 to 1.0 (no crop) and sweep 88–108 MHz. Look for spikes and dips repeating at the step spacing: these are the DC spikes and the filter edges of each capture, which the crop removes.

### Part D: Listening and recording with GQRX

GQRX is a ready-made SDR receiver and spectrum analyser for the Deep Radio<sup>®</sup> Receiver. It shows up to 2.4 MHz of spectrum as a live spectrum and waterfall, demodulates AM, FM, SSB and CW signals, and records audio and IQ samples. Later experiments use it to watch transmitted signals, to correct the frequency error of the receiver, and to record IQ samples for Inspectrum ([Experiment 6](exp06-spectrograms-and-the-time-frequency-trade-off.md)).

#### Configure the receiver SDR (first time only)

1.  Connect the antenna and the receiver SDR. Open the terminal and run `startWiGuy`, then click **Spectrum Analyzer (GQRX)** (Figure 5.4).

2.  If the window title shows `file=/path/to/your/file…`, GQRX is not yet using the receiver SDR. Click the **Configure I/O devices** button (2 in Figure 5.5).

3.  In **Device**, select the receiver SDR device. Set **Input rate** to 2400000, **Decimation** to None and **Bandwidth** to 0 (automatic), and click **OK**.

![GQRX opened from the WiGuy Launcher](images/exp05-fig3.webp)

*Figure 5.4: GQRX opened from the WiGuy Launcher*

#### Start the receiver and tune

![Main parts of the GQRX window](images/exp05-fig4.webp)

*Figure 5.5: Main parts of the GQRX window*

**Parts of the GQRX window (Figure 5.5)**

| **No.** | **Part**                             | **Use**                                                                           |
|:--------|:-------------------------------------|:----------------------------------------------------------------------------------|
| 1       | Start DSP                            | Starts and stops reception                                                        |
| 2       | Configure I/O devices                | Selects the SDR, sample rate and audio output                                     |
| 3       | Frequency display                    | Tuned frequency; point at a digit and turn the mouse wheel, or type a new value   |
| 4       | Spectrum (panadapter)                | Power against frequency; click a signal to move the receiver filter to it         |
| 5       | Waterfall                            | Spectrum history; time runs downwards and colour shows power                      |
| 6       | Receiver Options                     | Filter offset, hardware frequency, filter width, mode, AGC and squelch            |
| 7       | Input controls and FFT Settings tabs | Gain, frequency correction and DC removal; FFT size, averaging and display ranges |
| 8       | Audio                                | Volume, mute and recording of the demodulated audio                               |

1.  Click **Start DSP** (1). The spectrum and waterfall begin to move.

2.  Set the frequency in the frequency display (3), for example to a local FM station.

3.  In **Input controls** (7), raise the gain until signals stand clearly above the noise, but stop before false signals appear.

4.  In **FFT Settings** (7), set the FFT size (for example 8192) and averaging, and adjust the dB ranges so that both the noise floor and the strongest signals are visible.

#### Listen to an FM station

#### Demodulation modes

**GQRX modes and typical signals**

| **Mode**            | **Typical bandwidth** | **Used for**                                        |
|:--------------------|:----------------------|:----------------------------------------------------|
| WFM (mono / stereo) | 150–200 kHz           | FM broadcast radio (88–108 MHz)                     |
| Narrow FM           | 5–12.5 kHz            | Two-way radio, amateur radio                        |
| AM                  | 5–10 kHz              | Aircraft radio (118–137 MHz), medium-wave broadcast |
| USB / LSB           | 2.4–3 kHz             | Single-sideband voice                               |
| CW                  | 0.2–0.5 kHz           | Morse code                                          |
| Raw I/Q             | —                     | Passing the IQ samples on without demodulation      |

1.  Click the centre of an FM station in the spectrum (4).

2.  In **Receiver Options** (6), set **Mode** to **WFM (stereo)** and **Filter width** to **Normal**.

3.  Adjust the volume in the **Audio** panel (8). Use **Rec** to save the audio as a WAV file.

#### Record IQ samples for Inspectrum

1.  Choose **Tools → I/Q recorder**, select a folder and click **Rec**. Click it again to stop.

2.  The recording is saved as a `.raw` file of 32-bit complex samples. Its name contains the centre frequency and sample rate, which are needed to open it in Inspectrum ([Experiment 6](exp06-spectrograms-and-the-time-frequency-trade-off.md)).

#### Tasks with GQRX

1.  **FM band.** Tune across 88–108 MHz and list the stations you can hear. Measure the bandwidth of one strong station from the spectrum and compare it with Carson’s rule ([Experiment 13](exp13-fm-transmission-and-reception.md)).

2.  **GSM bursts.** Look at the GSM-900 downlink band (935–960 MHz). Observe the 200 kHz-wide carriers and their bursty pattern in the waterfall.

3.  **Aircraft band (optional).** Listen in AM mode between 118 and 137 MHz and note how the signals appear only while someone is speaking.

Observe and listen only to broadcast, amateur and test signals; listening to or decoding private communications is not permitted.

### Part E: Identifying the 2G, 4G and 5G bands

![Mobile bands in India between 50 MHz and 3.8 GHz](images/exp05-fig5.webp)

*Figure 5.6: Mobile bands in India between 50 MHz and 3.8 GHz*

1.  Compare the printed list of occupied ranges and the plot `sweep.png` with Figure 5.6 and the band table.

2.  For each band, use the live view of Part A to look at the signals in detail. Decide from Table “How each technology appears” whether they are GSM carriers, LTE blocks or 5G NR blocks, and whether the band is FDD (continuous) or TDD (switching on and off).

3.  Measure the edges of each block and estimate its bandwidth. A flat block about 9 MHz wide is a 10 MHz LTE carrier; a flat block about 18 MHz wide is a 20 MHz carrier; a block tens of MHz wide in 3300–3670 MHz is 5G NR.

4.  Fill in the observation table.

**Observation table**

| **Band**      | **Expected downlink (MHz)** | **Observed occupied ranges (MHz)** | **Block widths (MHz)** | **FDD / TDD** | **Technology**   |
|:--------------|:----------------------------|:-----------------------------------|:-----------------------|:--------------|:-----------------|
| FM            | 88–108                      |                                    |                        | –             | FM broadcast     |
| 700 MHz       | 758–803                     |                                    |                        |               |                  |
| 800 MHz       | 869–894                     |                                    |                        |               |                  |
| 900 MHz       | 925–960                     |                                    |                        |               |                  |
| 1800 MHz      | 1805–1880                   |                                    |                        |               |                  |
| 2100 MHz      | 2110–2170                   |                                    |                        |               |                  |
| 2300 MHz      | 2300–2380                   |                                    |                        |               |                  |
| 2500 MHz      | 2535–2555, 2635–2655        |                                    |                        |               |                  |
| 3300 MHz      | 3300–3670                   |                                    |                        |               |                  |
| Wi-Fi 2.4 GHz | 2400–2483.5                 |                                    |                        | unlicensed    | WLAN / Bluetooth |

### Part F: Checking the bands with a smartphone

A smartphone always knows which cell, band and channel it is connected to. Cell-information apps display this, which makes it easy to confirm what the sweep found. Examples are *Network Cell Info Lite*, *NetMonster* and *CellMapper* on Android. On Android, dialling `*#*#4636#*#*` opens a phone-information menu on many models, and on an iPhone, dialling `*3001#12345#*` opens the Field Test Mode; the information they show varies with the phone model.

1.  Install a cell-information app and open it. Allow the location permission it requests (Android needs it to read cell information).

2.  Note the operator, the technology (2G/GSM, 4G/LTE or 5G/NR), the **band** (for example B3, B40 or n78) and the **channel number**: ARFCN for GSM, EARFCN for LTE and NR-ARFCN for 5G. Note also the signal strength (RSRP for LTE and NR).

3.  Calculate the downlink frequency from the channel number. For GSM, use Table 32.1 ([Experiment 32](exp32-gsm-cell-scanning-and-frequency-correction.md)). For LTE: *F*~DL~ = *F*~DL,low~ + 0.1 × (*N*~DL~ − *N*~Offs,DL~) MHz, with the band constants in the table below. For example, EARFCN 1350 in band 3 gives 1805 + 0.1 × (1350 − 1200) = 1820 MHz.

4.  For 5G NR, the NR-ARFCN *N* gives the frequency directly: *F* = 0.005 *N* MHz below 3 GHz, and *F* = 3000 + 0.015 × (*N* − 600000) MHz from 3 to 24.25 GHz. For example, NR-ARFCN 636666 is 3000 + 0.015 × 36666 ≈ 3550 MHz in band n78.

5.  Tune the live view of Part A to the calculated frequency and check that a signal of the expected type and width is there. Moving to another place or switching on mobile data and starting a download can make the phone change band; repeat for each band it uses. Phones from different operators show different bands.

**LTE downlink channel constants**

| **Band** | **F_DL_low (MHz)** | **N_Offs_DL** | **EARFCN range** |
|:---------|:-------------------|:--------------|:-----------------|
| B1       | 2110               | 0             | 0–599            |
| B3       | 1805               | 1200          | 1200–1949        |
| B5       | 869                | 2400          | 2400–2649        |
| B8       | 925                | 3450          | 3450–3799        |
| B28      | 758                | 9210          | 9210–9659        |
| B40      | 2300               | 38650         | 38650–39649      |
| B41      | 2496               | 39650         | 39650–41589      |

## Conclusion

The SDR turned a band of the radio spectrum into IQ samples whose spectrum and waterfall showed the signals present; the FFT size set the resolution, the gain and averaging set how weak a signal could be seen, and the frequency error of the receiver was measured and removed. Retuning in steps of 0.8 *f*~s~ and joining the averaged captures extended the view to 50 MHz – 6 GHz. Comparing the occupied ranges with the Indian band allotment, recognising the shapes of GSM, LTE and 5G NR signals, and checking with a smartphone app identified the active 2G, 4G and 5G bands, while max hold and the waterfall revealed the intermittent Wi-Fi and TDD signals.
