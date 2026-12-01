# The Platform

Deep Radio is a software-defined radio (SDR) platform from BaSig Wireless Laboratories. In an SDR, modulation, filtering and demodulation run in software, so the same hardware can be used to study and build many different wireless systems. Deep Radio adds the tools to apply machine learning to those signals.

## What's in the box

Each setup has two stations. Each station has a radio unit, a monitor, a keyboard and a mouse.

- **Transmitter station:** transmits and receives, 50 MHz – 6 GHz.
- **Receiver station:** receives only. 50 MHz – 1.7 GHz on Deep Radio, 50 MHz – 6 GHz on Deep Radio Pro.

Both stations come with GNU Radio Companion, GQRX, Inspectrum, QSpectrumAnalyzer and the WiGuy launcher, and are programmed with Python, C and GNU Radio.

<figure markdown>
![Deep Radio transmitter and receiver with a nearby cell tower, and the platform's application areas](images/deep-radio-capabilities.webp)
<figcaption>What you can do with Deep Radio</figcaption>
</figure>

## What you can do with it

- **Over-the-air links:** audio over AM and FM; text over BPSK and QPSK modems; 5G NR waveform generation and OFDM.
- **Channel analysis:** verify AWGN and Rayleigh/Rician fading distributions and autocorrelation properties; measure BER.
- **Machine learning:** modulation classification, channel gain prediction, ON/OFF activity prediction and spectrum sensing.
- **Spectrum analysis:** 50 MHz – 6 GHz, including GSM, LTE and 5G NR signals from nearby cell towers.
- **Jamming:** Wi-Fi, 4G and 5G jamming, in a shielded or cabled setup only.
- **YESDR:** integration with the [YESDR framework](https://yesdr-standard.org).

!!! warning "Transmitting and jamming are regulated"
    Over-the-air transmission is only permitted in bands and at power levels allowed by your national regulator, and operating a jammer is generally prohibited except by authorised agencies. Run jamming experiments only with cabled connections and attenuators or inside a shielded enclosure, and check your institution's licence before transmitting over the air.

## Editions and specifications

| | Deep Radio – Transmitter | Deep Radio – Receiver | Deep Radio Pro – Transmitter | Deep Radio Pro – Receiver |
|---|---|---|---|---|
| **Frequency range** | 50 MHz – 6 GHz | 50 MHz – 1.7 GHz | 50 MHz – 6 GHz | 50 MHz – 6 GHz |
| **Max. sampling rate** | 20 MS/s | 2.4 MS/s | 20 MS/s | 20 MS/s |
| **Capability** | Transmit + receive | Receive | Transmit + receive | Receive |
| **Memory** | 128 GB SSD, 8 GB RAM | 128 GB SSD, 8 GB RAM | 128 GB SSD, 16 GB RAM | 128 GB SSD, 16 GB RAM |
| **Coverage** | 50 ft line of sight | – | 50 ft line of sight | – |
| **Antennas** | 1 | 1 | 1 | 1 |

**Choose Deep Radio Pro** if you need to receive above 1.7 GHz (for example Wi-Fi or higher cellular bands) or need wider receive bandwidth.

## Who it's for

- **Laboratory courses:** Digital Signal Processing, Analog Communications, Digital Communications, Wireless Communications and Machine Learning for Wireless Communications.
- **Projects:** B.E./B.Tech final-year projects, M.E./M.Tech dissertations, M.S. research and Ph.D. prototype development.

**Next:** start with [Experiment 1](experiments/exp01-using-the-embedded-python-block-in-gnu-radio-companion.md), or see [all experiments](experiments/index.md).
