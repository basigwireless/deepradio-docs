# Experiment 5: Live Spectrum Monitoring using QSpectrumAnalyzer

## Aim

To monitor wide bands of the radio spectrum in real time with QSpectrumAnalyzer, to identify the signals present, and to study how the bin size, gain, crop, averaging and peak-hold settings affect the measurement.

## What you will learn

-   How a swept spectrum analyser covers a band much wider than the SDR’s sampling rate by tuning in steps (hops)

-   How the bin size sets the frequency resolution and the sweep time

-   What max hold, min hold, averaging, smoothing and persistence show, and when to use each

-   How to read the spectrum and spectrogram (waterfall) to identify continuous, bursty and hopping signals

-   How to record sweeps to a file and analyse them in Python

**Hardware:** the Deep Radio<sup>®</sup> Transmitter unit (its SDR receives from 50 MHz to 6 GHz) for wide sweeps up to 6 GHz, or the Deep Radio<sup>®</sup> Receiver for bands up to 1.76 GHz, each with an antenna suited to the band. **Software:** QSpectrumAnalyzer with the `hackrf_sweep` backend (Deep Radio<sup>®</sup> Transmitter) or the `soapy_power` backend (Deep Radio<sup>®</sup> Receiver); Python 3 with NumPy and Matplotlib for Part F.

## QSpectrumAnalyzer controls

Table 5.1 lists the controls in the right-hand panel of the window (Figure 5.1).

**Table 5.1: QSpectrumAnalyzer controls**

| **Control**                   | **Function**                                                                                                               |
|:------------------------------|:---------------------------------------------------------------------------------------------------------------------------|
| Start / Stop                  | Start or stop continuous sweeping.                                                                                         |
| Single shot                   | Perform one sweep only.                                                                                                    |
| Start, Stop (MHz)             | The first and last frequency of the sweep.                                                                                 |
| Bin size (kHz)                | The frequency spacing of the FFT bins (Equation 5.2).                                                                      |
| Interval (s)                  | The time between the start of successive sweeps; 0 sweeps as fast as possible.                                             |
| Gain (dB)                     | The receiver gain passed to the backend.                                                                                   |
| Corr. (ppm)                   | Frequency correction for the SDR’s oscillator error, measured as in Experiment 4.                                          |
| Crop (%)                      | The fraction of each hop discarded at its edges, to remove the filter roll-off and the DC spike at the centre of each hop. |
| Main curve, Colors…           | Show the latest sweep, and choose the colours of the traces.                                                               |
| Max. hold, Min. hold, Average | The trace modes of Equations (5.3) and (5.4).                                                                              |
| Smoothing, Persistence (…)    | Turn the modes on, and set their length and window with the “…” button.                                                    |
| Levels                        | Sets the power range shown by the colours of the spectrogram.                                                              |

The backend, the device, the sample rate and the spectrogram history are chosen in the **Settings** dialog, opened from the main menu of the window. The status bar at the bottom shows the sweep time and the display rate (FPS), and moving the mouse over the spectrum shows the frequency and power under the cursor (top right of the plot).

## Procedure

### Part A: Start QSpectrumAnalyzer and select the backend

1.  Connect the antenna to the Deep Radio<sup>®</sup> Transmitter unit (or to the Deep Radio<sup>®</sup> Receiver for bands below 1.76 GHz).

2.  Type `qspectrumanalyzer` in the Linux terminal. The QSpectrumAnalyzer window opens.

3.  Open **Settings** from the main menu. Set the **Backend** to `hackrf_sweep` for the Deep Radio<sup>®</sup> Transmitter, or to `soapy_power` for the Deep Radio<sup>®</sup> Receiver (with a sample rate of 2.4 MS/s), and click **OK**.

### Part B: Sweep 2–3 GHz and identify the signals

1.  With the Deep Radio<sup>®</sup> Transmitter and `hackrf_sweep`, enter **Start** 2000 MHz, **Stop** 3000 MHz and **Bin size** 100 kHz. Set the **Gain** to about 50 dB, **Interval** to 0 and **Crop** to 0.

2.  Tick **Main curve** and **Max. hold**, and click **Start**. The power spectrum and the spectrogram are displayed (Figure 5.1).

3.  Note the sweep time in the status bar, and compare it with the number of hops from Equation (5.1) in the book.

4.  Move the mouse over each signal and note its start frequency, stop frequency and peak power. Record them in a table such as Table 5.2.

5.  Identify each signal with the band tables of Experiment 8. Look at the spectrogram to decide whether each signal is continuous, bursty or hopping.

<figure markdown>
![QSpectrumAnalyzer sweeping 2–3 GHz with max hold (red) and the latest sweep (yellow)](images/exp05-fig1.webp)
<figcaption>Figure 5.1: QSpectrumAnalyzer sweeping 2–3 GHz with max hold (red) and the latest sweep (yellow)</figcaption>
</figure>

**Table 5.2: Example observation table**

| **Frequency range** | **Width** | **Peak power** | **Time behaviour**  | **Likely service**              |
|:--------------------|:----------|:---------------|:--------------------|:--------------------------------|
| 2110–2170 MHz       |           |                | Continuous          | LTE / 5G downlink (band 1 / n1) |
| 2300–2400 MHz       |           |                | Continuous, varying | LTE TDD (band 40)               |
| 2400–2483.5 MHz     |           |                | Bursty              | Wi-Fi and Bluetooth (ISM band)  |

### Part C: Sweep the FM broadcast band

1.  Change to the Deep Radio<sup>®</sup> Receiver and the `soapy_power` backend (or keep the Deep Radio<sup>®</sup> Transmitter).

2.  Enter **Start** 88 MHz, **Stop** 108 MHz and **Bin size** 10 kHz, set **Crop** to 20 %, and click **Start**.

3.  Count the FM stations. Note that each station occupies about 200 kHz and that the stations stand on a 100 kHz or 200 kHz grid. Compare the list with the stations heard in GQRX in Experiment 4.

### Part D: Effect of the bin size and crop

1.  Repeat the 2–3 GHz sweep of Part B with bin sizes of 1000 kHz, 100 kHz and 10 kHz. For each, note the sweep time and how well the edges and the internal structure of the signals are resolved.

2.  In the FM band sweep of Part C, change the **Crop** from 20 % to 0 %. Look for spikes and dips repeating at the hop spacing: these are the DC spikes and filter edges of each hop that the crop removes.

### Part E: Trace modes

1.  In the 2–3 GHz sweep, untick **Max. hold** and tick **Min. hold**. Note which signals remain: these are the continuous ones.

2.  Clear the traces (stop and start the sweep), and tick **Average**. Observe how the noise floor becomes smoother as more sweeps are averaged, and estimate the noise floor level.

3.  Tick **Persistence** and watch the Wi-Fi band: the brightness of the trace shows how often each part of the band is used.

4.  Tick **Smoothing** and compare the trace with and without it.

5.  Generate traffic on a nearby Wi-Fi network (for example by streaming a video on a phone) and watch the 2.4 GHz band in max hold and in the spectrogram. Identify the Wi-Fi channel in use from its centre frequency (channel 1 at 2412 MHz, channel 6 at 2437 MHz, channel 11 at 2462 MHz).

### Part F: Record sweeps and analyse them in Python

The `hackrf_sweep` backend can also be run directly from the terminal to save sweeps to a file for later analysis. Stop QSpectrumAnalyzer first, since only one program can use the SDR at a time. The command below records 20 sweeps of 2–3 GHz with 100 kHz bins:

```bash
hackrf_sweep -f 2000:3000 -w 100000 -l 32 -g 20 -N 20 -r sweep.csv
```

Here `-f` gives the start and stop frequencies in MHz, `-w` the bin size in Hz, `-l` and `-g` the LNA and VGA gains in dB, `-N` the number of sweeps and `-r` the output file. Each line of the file holds the date, the time, the low and high frequencies of a 5 MHz segment, the bin size, the number of samples, and then the power of each bin in dB. The program below reads the file and plots the average and the maximum over the sweeps.

```python
import numpy as np
import matplotlib.pyplot as plt
from collections import defaultdict

power = defaultdict(list)                  # frequency (Hz) -> list of powers (dB)
with open('sweep.csv') as fh:
    for line in fh:
        parts = [p.strip() for p in line.split(',')]
        hz_low = float(parts[2])
        bin_w = float(parts[4])
        values = [float(v) for v in parts[6:]]
        for i, p in enumerate(values):
            f = hz_low + (i + 0.5) * bin_w     # centre of bin i
            power[f].append(p)

freqs = np.array(sorted(power))
avg = np.array([np.mean(power[f]) for f in freqs])
peak = np.array([np.max(power[f]) for f in freqs])

plt.figure(figsize=(10, 5))
plt.plot(freqs / 1e6, peak, 'r', label='Max hold')
plt.plot(freqs / 1e6, avg, 'b', label='Average')
plt.xlabel('Frequency (MHz)')
plt.ylabel('Power (dB)')
plt.legend()
plt.grid(True)
plt.show()

## Fraction of time each 100 kHz bin is above a threshold (occupancy)
threshold = np.median(avg) + 10            # 10 dB above the median noise floor
occ = np.array([np.mean(np.array(power[f]) > threshold) for f in freqs])
print(f"Bins occupied more than half the time: {np.sum(occ > 0.5)} of {len(freqs)}")
```

## Conclusion

QSpectrumAnalyzer turns an SDR into a wideband swept spectrum analyser by tuning in hops and joining the spectra. The bin size trades frequency resolution against sweep time, the crop removes the artefacts at the edges and centre of each hop, and the trace modes reveal different aspects of the spectrum: max hold captures intermittent signals, min hold shows continuous ones, and averaging reveals weak signals near the noise floor. Together with the spectrogram, these make it possible to identify the services in a band from their frequency, width and behaviour in time.
