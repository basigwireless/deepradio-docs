# Experiment 35: Wideband Jamming of a Test Link

!!! warning
    **Legal and safety warning — read before starting.** Transmitting a jamming signal over the air is illegal in India (Indian Telegraph Act and Wireless Telegraphy Act) and in almost every country, and it disrupts other people’s communications, including emergency calls. This experiment must be performed **only** inside a shielded enclosure (an RF test box, a Faraday cage or an anechoic chamber) or in a licensed, authorised test facility, and only against a test link that you own and control. Never radiate a jamming signal into the open air, and never aim it at any live network. Keep the transmit gain as low as possible. The shipped program’s default frequency list points at live cellular bands; do not transmit on those over the air. Your institution is responsible for ensuring the setup is compliant before any transmission.

## Aim

To understand how a wideband frequency-hopping jammer works, and to observe, inside a shielded enclosure, how it degrades a known test link that you set up yourself. The jamming effect is observed on your own receiver; no live network is involved.

## What you will learn

-   What a jammer is, and the difference between barrage, spot, swept and frequency-hopping jamming

-   Why a wideband chirp is used as the jamming waveform

-   How the jamming-to-signal ratio decides whether a link fails

-   How the transmitter and GUI programs generate and control the jamming signal

-   How to measure the effect of jamming on a controlled test link in a safe setup

**Hardware:** Deep Radio<sup>®</sup> Transmitter unit (the jammer) and a separate test link to disrupt — for example the OFDM transmitter of [Experiment 23](exp23-ofdm-transmission-and-spectrum-analysis.md) as the “victim transmitter” and a receiver running GQRX as the “victim receiver”. **All three must be inside the same shielded enclosure. Software:** `jammer.py` and `jammerGui.py` (Python 3 with NumPy, SciPy, SoapySDR and Tkinter).

## Procedure

The whole setup must be inside a shielded enclosure (Figure 35.3). Nothing is radiated into the open air.

<figure markdown>
![Safe test setup inside a shielded enclosure](images/exp35-fig1.webp)
<figcaption>Figure 35.3: Safe test setup inside a shielded enclosure</figcaption>
</figure>

1.  Set up a test link that you control inside the enclosure. The simplest is the OFDM transmitter of [Experiment 23](exp23-ofdm-transmission-and-spectrum-analysis.md) as the victim transmitter, tuned to a convenient frequency such as 700 MHz, and a receiver running GQRX as the victim receiver at the same frequency. Confirm that GQRX sees the test signal clearly.

2.  Place the Deep Radio<sup>®</sup> Transmitter running the jammer in the same enclosure, with a short antenna. Close the enclosure.

3.  On the jammer PC, start the GUI:

    ```bash
    $ python3 jammerGui.py
    ```

4.  Set a low **TX Gain** (for example 20 dB). Set **Sampling Rate** to 30000000, **Number of Samples** to 4096 and **Hop Interval** to 0.2. In **Frequency List**, enter only your test-link frequency, for example `700000000`. Do not leave the default live-band frequencies.

5.  Watch the victim receiver in GQRX. Click **Start Jamming**. A 30 MHz-wide chirp block should appear centred on your test frequency, and the test signal should be harder to see. Note the status shows JAMMING.

6.  Raise the TX gain a little at a time and watch how the chirp block grows and the test signal disappears into it. This shows the J/S threshold of Equation (35.1) in the book.

7.  Add more frequencies to the list (for example a second test transmitter on another frequency) and watch the jammer hop between them. A shorter hop interval covers them faster.

8.  Click **Stop Jamming** when finished. The chirp block disappears and the test signal returns. Press Exit.

## Conclusion

A wideband frequency-hopping jammer transmits a 30 MHz chirp at each of several frequencies in turn. Inside a shielded enclosure, it was shown to raise the interference across a 30 MHz block and to break a controlled test link once the jamming-to-signal ratio passed a threshold. Jamming must never be done over the air, where it is illegal and dangerous.
