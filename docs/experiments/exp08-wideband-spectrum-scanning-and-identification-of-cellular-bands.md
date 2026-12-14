# Experiment 8: Wideband Spectrum Scanning and Identification of Cellular Bands

## Aim

To scan the radio spectrum from 50 MHz to 3.8 GHz with the Deep Radio<sup>®</sup> Source in Deep Radio<sup>®</sup> Forge, and to identify the active 2G, 4G, 5G and Wi-Fi (WLAN) bands by comparing the measured spectrum with the band allotment in India and with the information shown by a smartphone app.

## What you will learn

-   How the sample rate and FFT size set the width and resolution of each spectrum capture

-   How a wide frequency range is covered by retuning the SDR in steps and joining the captures

-   How to control a Deep Radio<sup>®</sup> Forge flowgraph from a Python script

-   Which frequency bands are used for 2G, 4G and 5G in India

-   How to recognise GSM, LTE, 5G NR and Wi-Fi signals, and FDD and TDD operation, in a spectrum and waterfall

-   How to confirm the bands with a smartphone cell-information app

**Hardware:** Deep Radio<sup>®</sup> Transmitter unit (its SDR receives from 50 MHz to 6 GHz) with a wideband antenna. The Deep Radio<sup>®</sup> Receiver covers only up to 1.76 GHz, so it can be used for the lower part of the scan only. **Software:** Deep Radio<sup>®</sup> Forge with the **Deep Radio<sup>®</sup> Source** block, Python 3 with NumPy and Matplotlib. **Optional:** an Android or iOS smartphone.

## Part A: Live band viewing in Deep Radio<sup>®</sup> Forge

This first flowgraph shows a live spectrum and waterfall around any frequency from 50 MHz to 3.8 GHz. It is used to look at each band in detail.

<figure markdown>
![Flowgraph for live band viewing](images/exp08-fig1.webp)
<figcaption>Figure 8.2: Flowgraph for live band viewing</figcaption>
</figure>

1.  Open Deep Radio<sup>®</sup> Forge and create a new flowgraph. In the **Options** block, set **ID** to `band_viewer` and **Generate Options** to *QT GUI*.

2.  Add the variables as GUI controls: **samp_rate**: a **QT GUI Chooser** with the options 10e6, 20e6, 40e6 and 56e6 (default 20e6).

    **center_freq**: a **QT GUI Range** from 50e6 to 3.8e9, step 100e3, default 942.5e6. Its widget lets you drag the slider or type a value.

    **gain**: a **QT GUI Range** from 0 to the maximum gain of the Deep Radio<sup>®</sup> Source, default 30.

3.  Add the **Deep Radio<sup>®</sup> Source** and set **Sample Rate** to `samp_rate`, **Center Frequency** to `center_freq` and **Gain** to `gain`.

4.  Add a **QT GUI Frequency Sink**: FFT Size 4096, Center Frequency `center_freq`, Bandwidth `samp_rate`, Average 0.2. Enable **Max Hold** in its control panel to keep the peaks visible.

5.  Add a **QT GUI Waterfall Sink** with the same Center Frequency and Bandwidth. Connect the output of the Deep Radio<sup>®</sup> Source to both sinks.

6.  Run the flowgraph. Type each centre frequency from the table below, look at the spectrum and waterfall, and fill in the observation table. At 20 MS/s one view is 20 MHz wide; use 56 MS/s for the wide bands, and step through the 2300 MHz, 2500 MHz and n78 bands in several views.

7.  Start with a moderate gain. If many signals appear at once at every frequency, or the noise floor rises with the gain, the receiver is overloaded by a strong nearby signal: reduce the gain.

**Suggested centre frequencies (downlink)**

| **Band**             | **Centre frequency**             | **Sample rate** | **What to look for**                    |
|:---------------------|:---------------------------------|:----------------|:----------------------------------------|
| FM broadcast         | 98 MHz                           | 20 MS/s         | FM stations (reference)                 |
| 700 MHz (B28/n28)    | 780.5 MHz                        | 56 MS/s         | 5G NR or BSNL 4G blocks                 |
| 800 MHz (B5)         | 881.5 MHz                        | 40 MS/s         | LTE blocks                              |
| 900 MHz (B8)         | 942.5 MHz                        | 40 MS/s         | GSM carriers and LTE blocks             |
| 1800 MHz (B3)        | 1820 and 1865 MHz                | 56 MS/s         | GSM carriers and LTE blocks             |
| 2100 MHz (B1)        | 2140 MHz                         | 56 MS/s         | LTE blocks                              |
| 2300 MHz (B40)       | 2325 and 2370 MHz                | 56 MS/s         | TDD LTE blocks                          |
| 2500 MHz (B41)       | 2545 and 2645 MHz                | 40 MS/s         | TDD LTE blocks                          |
| 3300 MHz (n78)       | 3325 to 3645 MHz in 50 MHz steps | 56 MS/s         | Wide 5G NR blocks                       |
| Wi-Fi 2.4 GHz (WLAN) | 2442 MHz                         | 56 MS/s         | Wi-Fi channels 1, 6, 11; Bluetooth dots |

## Part B: Automatic sweep from 50 MHz to 3.8 GHz

The second flowgraph computes an averaged spectrum and makes it available to a Python script, which retunes the Deep Radio<sup>®</sup> Source step by step and joins the results (Figure 8.3).

<figure markdown>
![Flowgraph spectrum_sweep.grc used by the sweep script](images/exp08-fig2.webp)
<figcaption>Figure 8.3: Flowgraph spectrum_sweep.grc used by the sweep script</figcaption>
</figure>

### Building the sweep flowgraph

1.  Create a new flowgraph and save it as `spectrum_sweep.grc`. In the **Options** block, set **ID** to `spectrum_sweep_fg` and **Generate Options** to *No GUI*.

2.  Add five **Variable** blocks: `center_freq` = 1e9, `samp_rate` = 56e6, `gain` = 30, `fft_len` = 1024 and `n_avg` = 100.

3.  Add and connect the blocks of Figure 8.3:

| **Block**           | **Settings**                                                                     | **Purpose**                                              |
|:--------------------|:---------------------------------------------------------------------------------|:---------------------------------------------------------|
| Deep Radio<sup>®</sup> Source   | Sample Rate `samp_rate`, Center Frequency `center_freq`, Gain `gain`             | Complex samples from the SDR                             |
| Stream to Vector    | Num Items `fft_len`                                                              | Groups the samples into blocks of N                      |
| FFT                 | FFT Size `fft_len`, Forward, Window `window.blackmanharris(fft_len)`, Shift: Yes | Spectrum of each block, with 0 Hz in the middle          |
| Complex to Mag\^2   | Vec Length `fft_len`                                                             | Power \|X(k)\|² of each bin                              |
| Integrate           | Type float, Decimation `n_avg`, Vec Length `fft_len`                             | Adds n_avg spectra: one averaged spectrum per n_avg FFTs |
| Probe Signal Vector | ID `probe`, Type float, Vec Length `fft_len`                                     | Holds the latest averaged spectrum for the script        |

1.  Click **Generate** (not Run). Deep Radio<sup>®</sup> Forge writes `spectrum_sweep_fg.py`, which contains a class `spectrum_sweep_fg`. For every variable, Deep Radio<sup>®</sup> Forge also creates methods such as `set_center_freq()` and `get_fft_len()`; calling `set_center_freq()` retunes the Deep Radio<sup>®</sup> Source exactly as moving the slider did in Part A.

2.  Save the sweep script below as `sweep_50M_3G8.py` in the same folder, and run it:

    ```bash
    $ python3 sweep_50M_3G8.py
    ```

### The sweep script

```python
#!/usr/bin/env python3
## sweep_50M_3G8.py - spectrum sweep from 50 MHz to 3.8 GHz with the Deep Radio Source
import time, csv
import numpy as np
import matplotlib.pyplot as plt
from spectrum_sweep_fg import spectrum_sweep_fg     # generated by Deep Radio Forge from spectrum_sweep.grc

F_START, F_STOP = 50e6, 3.8e9      # sweep range (Hz)
FS = 56e6                          # sample rate (S/s), at most 56 MS/s
GAIN = 30                          # receive gain (dB)
KEEP = 0.8                         # fraction of each capture that is used
SETTLE = 0.05                      # wait after each retune (s)
THRESH_DB = 10                     # "occupied" = this far above the noise floor (dB)

BANDS = [('FM', 88, 108), ('B28/n28 700', 758, 803), ('B5 800', 869, 894), ('B8 900', 925, 960),
         ('B3 1800', 1805, 1880), ('B1 2100', 2110, 2170), ('B40 2300 TDD', 2300, 2400),
         ('Wi-Fi 2.4G', 2400, 2483.5), ('B41 2500 TDD', 2496, 2690), ('n78 5G TDD', 3300, 3670)]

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
    freqs.append(fc + bins[use] * FS / N)    # Equation (8.1) in the book: bin k at fc + k fs/N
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

## Part C: Identifying the 2G, 4G and 5G bands

<figure markdown>
![Mobile bands in India between 50 MHz and 3.8 GHz](images/exp08-fig3.webp)
<figcaption>Figure 8.4: Mobile bands in India between 50 MHz and 3.8 GHz</figcaption>
</figure>

1.  Compare the printed list of occupied ranges and the plot `sweep.png` with Figure 8.4 and the band table.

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

## Part D: Checking the bands with a smartphone

A smartphone always knows which cell, band and channel it is connected to. Cell-information apps display this, which makes it easy to confirm what the sweep found. Examples are *Network Cell Info Lite*, *NetMonster* and *CellMapper* on Android. On Android, dialling `*#*#4636#*#*` opens a phone-information menu on many models, and on an iPhone, dialling `*3001#12345#*` opens the Field Test Mode; the information they show varies with the phone model.

1.  Install a cell-information app and open it. Allow the location permission it requests (Android needs it to read cell information).

2.  Note the operator, the technology (2G/GSM, 4G/LTE or 5G/NR), the **band** (for example B3, B40 or n78) and the **channel number**: ARFCN for GSM, EARFCN for LTE and NR-ARFCN for 5G. Note also the signal strength (RSRP for LTE and NR).

3.  Calculate the downlink frequency from the channel number. For GSM, use Table 26.1 in the book ([Experiment 26](exp26-decoding-gsm-control-signals.md)). For LTE: *F*~DL~ = *F*~DL,low~ + 0.1 × (*N*~DL~ − *N*~Offs,DL~) MHz, with the band constants in the table below. For example, EARFCN 1350 in band 3 gives 1805 + 0.1 × (1350 − 1200) = 1820 MHz.

4.  For 5G NR, the NR-ARFCN *N* gives the frequency directly: *F* = 0.005 *N* MHz below 3 GHz, and *F* = 3000 + 0.015 × (*N* − 600000) MHz from 3 to 24.25 GHz. For example, NR-ARFCN 636666 is 3000 + 0.015 × 36666 ≈ 3550 MHz in band n78.

5.  Tune the live view of Part A to the calculated frequency and check that a signal of the expected type and width is there. Moving to another place or switching on mobile data and starting a download can make the phone change band; repeat for each band it uses. Phones from different operators show different bands.

**LTE downlink channel constants**

| **Band** | **F_DL_low (MHz)** | **N_Offs_DL** | **EARFCN range** |
|:---------|:-------------------|:--------------|:-----------------|
| B1       |                    |               | –599             |
| B3       |                    |               | –1949            |
| B5       |                    |               | –2649            |
| B8       |                    |               | –3799            |
| B28      |                    |               | –9659            |
| B40      |                    |               | –39649           |
| B41      |                    |               | –41589           |

## Conclusion

The Deep Radio<sup>®</sup> Source in Deep Radio<sup>®</sup> Forge scanned the spectrum from 50 MHz to 3.8 GHz by retuning in steps of 0.8 *f*~s~ and joining the averaged captures. Comparing the occupied ranges with the Indian band allotment, and recognising the shapes of GSM, LTE and 5G NR signals, identified the active 2G, 4G and 5G bands. A smartphone cell-information app confirmed the bands and channels in use.
