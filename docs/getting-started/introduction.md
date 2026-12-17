# Introduction to Deep Radio<sup>®</sup>

Deep Radio<sup>®</sup> is a software-defined radio (SDR) platform from BaSig Wireless Laboratories. In an SDR, many functions that are normally built into radio hardware, such as modulation, filtering and demodulation, are carried out in software on a computer. This makes it possible to study and build many different wireless systems with the same equipment.

Deep Radio<sup>®</sup> is designed to:

- teach and learn the fundamentals of signal processing and wireless communications

- process real-time signals

- develop deep learning applications in the wireless domain

The platform has two units, the **Deep Radio<sup>®</sup> Transmitter** and the **Deep Radio<sup>®</sup> Receiver**. The Transmitter can transmit and receive over 50 MHz to 6 GHz, at sample rates up to 20 MS/s. On the standard Deep Radio<sup>®</sup>, the Receiver can only receive, over 50 MHz to 1.76 GHz; on Deep Radio<sup>®</sup> Pro, it can also transmit and receive over 50 MHz to 6 GHz. Both units have a monitor, keyboard and mouse, and they are programmed with Python, C and YESDR Studio.

<figure markdown>
![Deep Radio® transmitter and receiver with a nearby cell tower and the platform application areas](images/intro-fig1.webp)
<figcaption>Overview of the Deep Radio<sup>®</sup> platform and its application areas</figcaption>
</figure>

## Application areas

- **Over-the-air transmission and reception:** audio transmission and reception using AM and FM; text transmission and reception using BPSK and QPSK modems; 5G waveform generation and OFDM signal transmission and reception

- **Channel modeling and analysis:** verification of AWGN and Rayleigh/Rician fading distributions; verification of autocorrelation properties; BER analysis of QPSK

- **Jamming:** jamming of WiFi signals and of 4G and 5G signals (in a shielded or cabled setup only; see the note below)

- **ML/DL applications:** channel gain prediction; on-off activity prediction; spectrum sensing; modulation classification

- **Spectrum analysis:** spectrum analyser from 50 MHz to 6 GHz; visualisation of GSM, LTE and 5G NR signals from cell towers

!!! warning "Transmitting and jamming are regulated"
    Over-the-air transmission is only permitted in bands and at power levels allowed by your national regulator, and operating a jammer is generally prohibited except by authorised agencies. Run jamming experiments only with cabled connections and attenuators or inside a shielded enclosure, and check your institution's licence before transmitting over the air.

## Editions

For a side-by-side summary of Deep Radio<sup>®</sup> and Deep Radio<sup>®</sup> Pro, see [Editions](editions.md).

## Sample experiments

The platform supports the following kinds of experiment:

- 2G, 3G and 4G live spectrum and band monitoring

- Live monitoring of GSM and 4G LTE stations

- Over-the-air text transmission and reception using BPSK and QPSK modems

- Verification of AWGN and small-scale fading channel distributions, and autocorrelation properties

- Visualisation and processing of GSM and LTE signals

- OFDM transmission and analysis

- Live AM and FM transmission and reception

- Jammer for cellular and WiFi channels

- Energy detection-based spectrum sensing

- Spectrum analysis from 50 MHz to 6 GHz

- ML-based spectrum activity prediction

- ML/DL-based modulation classification (BPSK, QPSK, GMSK, 16QAM, 64QAM and others)

- 5G signal generation and transmission

- Integration with the YESDR framework ([yesdr-standard.org](https://yesdr-standard.org))

The experiments run in **YESDR Studio**, the lab software installed on both units, together with GQRX, Inspectrum and Python scripts where an experiment names them. Start YESDR Studio from the applications menu or with `yesdr-studio` in a terminal. The [Experiments](../experiments/index.md) page lists all 57 experiments of the book by part.
