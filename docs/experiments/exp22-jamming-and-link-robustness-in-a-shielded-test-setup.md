# Experiment 22: Jamming and Link Robustness in a Shielded Test Setup

!!! info "From the book"
    Part VI, Digital Communications. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To understand how a wideband frequency-hopping jammer works, and to observe, inside a shielded enclosure, how it degrades a known test link that you set up yourself. The jamming effect is observed on your own receiver; no live network is involved.

## What you will learn

-   What a jammer is, and the difference between barrage, spot, swept and frequency-hopping jamming

-   Why a wideband chirp is used as the jamming waveform

-   How the jamming-to-signal ratio decides whether a link fails

-   How the transmitter and GUI programs generate and control the jamming signal

-   How to measure the effect of jamming on a controlled test link in a safe setup

**Hardware:** Deep Radio<sup>®</sup> Transmitter unit (the jammer) and a separate test link to disrupt — for example the OFDM transmitter of [Experiment 24](exp24-ofdm-fundamentals-subcarriers-ifft-and-cyclic-prefix.md) as the “victim transmitter” and a receiver running GQRX as the “victim receiver”. **All three must be inside the same shielded enclosure. Software:** `jammer.py` and `jammerGui.py` (Python 3 with NumPy, SciPy, SoapySDR and Tkinter).

## The jammer programs

The jammer has two parts: `jammer.py` generates and transmits the signal, and `jammerGui.py` provides the window that collects the settings and launches `jammer.py`. Figure 22.2 shows the window.

![The Wideband Jammer window](images/exp22-fig1.webp)

*Figure 22.2: The Wideband Jammer window*

**Controls of the Wideband Jammer window**

| **Control**         | **Default** | **Meaning**                                                                                                        |
|:--------------------|:------------|:-------------------------------------------------------------------------------------------------------------------|
| Sampling Rate (Hz)  | 20000000    | Sample rate of the transmitted signal; also the width of the chirp (20 MHz).                                       |
| TX Gain (dB)        | 60          | Transmit gain. Keep it as low as the experiment allows.                                                            |
| Number of Samples   | 4096        | Length of one chirp burst sent at each hop.                                                                        |
| Hop Interval (s)    | 1           | Time spent at each frequency before hopping.                                                                       |
| Frequency List (Hz) | —           | Comma-separated list of centre frequencies to hop through. Replace the defaults with your own test-link frequency. |
| Start Jamming       | —           | Launches `jammer.py` with these settings as a separate process.                                                    |
| Stop Jamming        | —           | Sends an interrupt to that process so it stops and closes the stream.                                              |
| Exit                | —           | Closes the window. Press Stop first.                                                                               |

The **information panel** repeats the settings and lists the hopping frequencies in MHz, and the **status line** shows IDLE, JAMMING or STOPPED.

### Code walkthrough: jammer.py

1.  **Arguments.** The transmitter script is started by the GUI with six command-line arguments: the sample rate, transmit gain, number of samples, hop interval and the frequency list (as JSON). It reads them from `sys.argv`:

    ```python
    sample_rate = float(sys.argv[1])
    tx_gain = float(sys.argv[2])
    num_samples = int(sys.argv[3])
    hop_interval = float(sys.argv[4])
    freq_list = json.loads(sys.argv[5])
    ```

2.  **Opening the SDR and the transmit stream.** It opens the SDR, sets the sample rate and gain, and starts a transmit stream of complex floats:

    ```python
    sdr = SoapySDR.Device()                 # opens the first SDR found
    sdr.setSampleRate(SoapySDR.SOAPY_SDR_TX, 0, sample_rate)
    sdr.setGain(SoapySDR.SOAPY_SDR_TX, 0, tx_gain)
    tx_stream = sdr.setupStream(SoapySDR.SOAPY_SDR_TX, SoapySDR.SOAPY_SDR_CF32, [0])
    sdr.activateStream(tx_stream)
    ```

3.  **Generating the chirp.** It builds the 20 MHz-wide chirp burst (Equation 22.2) once, before the loop, and scales it to half the full scale:

    ```python
    t = np.linspace(0, 1, num_samples, endpoint=False)
    tx_signal = chirp(t, f0=-10e6, f1=10e6, t1=1, method='linear')
    tx_signal = np.exp(2j * np.pi * tx_signal)        # see the note below
    tx_signal = (tx_signal * 0.5).astype(np.complex64)
    ```

4.  **Hopping loop.** It loops forever over the frequency list, retuning the transmitter to each frequency, sending one chirp burst and waiting the hop interval, until the user presses Stop (which sends a keyboard interrupt):

    ```python
    while True:
        for freq in freq_list:
            sdr.setFrequency(SoapySDR.SOAPY_SDR_TX, 0, float(freq))
            sr = sdr.writeStream(tx_stream, [tx_signal], num_samples)
            time.sleep(hop_interval)
    ```

5.  **Clean-up.** On interrupt, the stream is deactivated and closed.

### Code walkthrough: jammerGui.py

1.  **Start button.** `start_jammer()` reads the fields, parses the frequency list, builds the command line and launches `jammer.py` as a separate process with `subprocess.Popen`. It uses `os.setsid` so that the jammer and any children get their own process group, which lets Stop end them all together. It refuses to start a second jammer if one is already running.

2.  **Stop button.** `stop_jammer()` sends an interrupt (`SIGINT`) to the whole process group, which triggers the `KeyboardInterrupt` handler in `jammer.py` so the stream is closed cleanly.

3.  **Information panel.** `update_info()` shows the settings and the frequency list in MHz.

4.  **Window layout.** The rest builds the window: the header, the configuration form with its entry boxes, the three buttons, the information label and the status line.

### Notes on the code

-   **The chirp is not a clean linear sweep.** `chirp(...)` returns a real cosine waveform whose value lies between −1 and 1; feeding that into `np.exp(2j*np.pi*...)` uses it as a *phase*, which produces a phase-modulated tone, not the intended frequency sweep. The energy is still spread over a band, so it still jams, but not evenly across a clean 20 MHz. To generate a true complex linear chirp (Equation 22.2), build the phase directly: `k = 20e6; tx_signal = np.exp(1j*(2*np.pi*(-10e6)*t + np.pi*k*t**2)).astype(np.complex64)` with `t = np.arange(num_samples)/sample_rate`.

-   **The duty cycle is very low.** Each hop sends one burst of `num_samples` samples (4096 samples at 20 MS/s ≈ 205 µs) and then sleeps for `hop_interval` (1 s). So the jammer transmits for only about 0.014% of the time at each frequency, which barely disturbs a link. For continuous jamming during the dwell, repeat `writeStream` in a loop until the dwell time has passed, instead of sleeping.

-   **No settling time after retuning.** `setFrequency` is followed immediately by `writeStream`; a short pause lets the synthesiser settle first.

-   **No transmit bandwidth is set.** Adding `sdr.setBandwidth(SOAPY_SDR_TX, 0, sample_rate)` matches the analog filter to the 20 MHz chirp.

-   **The default frequencies target live bands.** The shipped list (2310, 2329, 881 MHz) lies in live LTE bands; replace it with your own test-link frequency before transmitting, and only inside the shielded enclosure.

## Procedure

The whole setup must be inside a shielded enclosure (Figure 22.3). Nothing is radiated into the open air.

![Safe test setup inside a shielded enclosure](images/exp22-fig2.webp)

*Figure 22.3: Safe test setup inside a shielded enclosure*

1.  Set up a test link that you control inside the enclosure. The simplest is the OFDM transmitter of [Experiment 24](exp24-ofdm-fundamentals-subcarriers-ifft-and-cyclic-prefix.md) as the victim transmitter, tuned to a convenient frequency such as 700 MHz, and a receiver running GQRX as the victim receiver at the same frequency. Confirm that GQRX sees the test signal clearly.

2.  Place the Deep Radio<sup>®</sup> Transmitter running the jammer in the same enclosure, with a short antenna. Close the enclosure.

3.  On the jammer PC, start the GUI:

    ```bash
    $ python3 jammerGui.py
    ```

4.  Set a low **TX Gain** (for example 20 dB). Set **Sampling Rate** to 20000000, **Number of Samples** to 4096 and **Hop Interval** to 0.2. In **Frequency List**, enter only your test-link frequency, for example `700000000`. Do not leave the default live-band frequencies.

5.  Watch the victim receiver in GQRX. Click **Start Jamming**. A 20 MHz-wide chirp block should appear centred on your test frequency, and the test signal should be harder to see. Note the status shows JAMMING.

6.  Raise the TX gain a little at a time and watch how the chirp block grows and the test signal disappears into it. This shows the J/S threshold of Equation (22.1).

7.  Add more frequencies to the list (for example a second test transmitter on another frequency) and watch the jammer hop between them. A shorter hop interval covers them faster.

8.  Click **Stop Jamming** when finished. The chirp block disappears and the test signal returns. Press Exit.

## Conclusion

A wideband frequency-hopping jammer transmits a 20 MHz chirp at each of several frequencies in turn. Inside a shielded enclosure, it was shown to raise the interference across a 20 MHz block and to break a controlled test link once the jamming-to-signal ratio passed a threshold. Jamming must never be done over the air, where it is illegal and dangerous.
