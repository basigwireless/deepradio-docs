# Introduction to Deep Radio<sup>®</sup>

Deep Radio<sup>®</sup> is a software-defined radio (SDR) platform from BaSig Wireless Laboratories for teaching, learning and research in wireless communication. In an SDR, the functions that a conventional radio carries out in dedicated hardware, such as modulation, filtering and demodulation, are carried out in software on a general-purpose computer. The same equipment can therefore be programmed to act as an FM receiver, a QPSK modem, an OFDM link, a spectrum analyser or a machine-learning classifier, simply by running a different program.

Deep Radio<sup>®</sup> is designed to:

- **Teach the fundamentals of signal processing and wireless communication** by letting students see and measure each concept, such as sampling, filtering, modulation, fading and synchronisation, on real radio signals as well as in simulation.

- **Capture and process real signals in real time**, from FM broadcast stations, GSM, LTE and 5G base stations, Wi-Fi networks and the platform's own transmitter.

- **Build complete over-the-air links**, with a transmitter and a receiver, so that the effects of noise, frequency offset, multipath fading and interference can be studied from end to end.

- **Develop and test machine-learning and deep-learning applications** for wireless systems, such as spectrum sensing, activity and channel prediction, and modulation classification, using data captured over the air.

- **Support research and prototyping**: every stage of the signal chain is open, and can be inspected, modified or replaced in Python, C or [YESDR Studio](yesdr-studio.md).

The platform has two units, the **Deep Radio<sup>®</sup> Transmitter** and the **Deep Radio<sup>®</sup> Receiver**. The Transmitter can transmit and receive over 50 MHz to 6 GHz, at sample rates up to 20 MS/s. On the standard Deep Radio<sup>®</sup>, the Receiver can only receive, over 50 MHz to 1.76 GHz; on Deep Radio<sup>®</sup> Pro, it can also transmit and receive over 50 MHz to 6 GHz. Both units have a monitor, keyboard and mouse, and they are programmed with Python, C and YESDR Studio.

<figure markdown>
![Deep Radio® transmitter and receiver with a nearby cell tower and the platform application areas](images/intro-fig1.webp)
<figcaption>Overview of the Deep Radio<sup>®</sup> platform and its application areas</figcaption>
</figure>

## Application areas

The 60 experiments of the book **Deep Radio<sup>®</sup>: Hands-On Wireless AI** are grouped into fifteen parts, all run in real time and over the air between the two units. The [Experiments](../experiments/index.md) page lists them by part.

- **Part I, Introduction to Deep Radio**: the platform (this page) and the [lab setup](lab-setup.md): network, remote login and file transfer.

- **Part II, Introduction to YESDR Studio** (Experiments 1–2): the [YESDR Studio](yesdr-studio.md) software, building flowgraphs in it and writing custom signal-processing blocks in Python.

- **Part III, Signal Fundamentals** (Experiments 3–9): transmitting the fundamental signals over the air and separating orthogonal signals; sampling rate and bandwidth; live and swept spectrum analysis and identification of the 2G, 4G, 5G and Wi-Fi bands in use; time-frequency analysis of IQ recordings; filter design; the occupied bandwidth of a transmitter; and text written into the spectrum and read on a waterfall.

- **Part IV, Channel Modeling** (Experiments 10–12): verification of the AWGN, Rayleigh and Rician channel models, autocorrelation and coherence time, real-time classification of fading, and intersymbol interference from the channel.

- **Part V, Analog Communications** (Experiments 13–14): FM demodulation and decoding of FM broadcast stations, and AM and FM transmission and reception.

- **Part VI, Digital Communications** (Experiments 15–24): matched filtering and detection of BPSK symbols, pulse shaping and eye diagrams, carrier recovery with the phase-locked loop and the Costas loop, symbol timing recovery with the Polyphase Clock Sync, over-the-air BPSK and QPSK links with carrier and timing recovery, bit error rate analysis, 16- to 256-QAM, QPSK with convolutional, turbo, polar and LDPC codes, the effect of wideband jamming on a test link, and LoRa-style chirp spread spectrum at spreading factors 7–12, decoded up to 20 dB below the noise.

- **Part VII, Multicarrier Communications: OFDM and OTFS** (Experiments 25–30): OFDM transmission with default YESDR Studio blocks, OFDM text links, colour images of any size, live video from a file, a USB camera or YouTube, OTFS on the delay-Doppler grid, and sound over the OFDM link at four qualities.

- **Part VIII, Radar and Wireless Sensing** (Experiments 31–32): a bistatic CW Doppler radar that shows people, fans and cars on a Doppler spectrogram, and indoor positioning by CSI fingerprinting with up to four anchors.

- **Part IX, Spread Spectrum: CDMA and Frequency Hopping** (Experiments 33–34): a CDMA downlink with a pilot and four users on one channel, Walsh and random codes, the near-far effect, a RAKE receiver and jamming; and a frequency-hopping link over 16 channels that rides out a narrowband interferer and shares the band with other keys.

- **Part X, 2G GSM** (Experiment 35): the control signals of live GSM base stations.

- **Part XI, 4G LTE** (Experiments 36–38): the synchronisation signals of live LTE cells; an LTE downlink and cell search in YESDR Studio that reads the physical cell ID, also of real cells; and decoding of the master information block from the PBCH.

- **Part XII, 5G NR** (Experiments 39–42): generation and transmission of 5G NR signals, an NR cell search that reads the physical cell ID, and decoding of the polar-coded MIB.

- **Part XIII, Cognitive Radio** (Experiment 43): energy-detection spectrum sensing.

- **Part XIV, Machine Learning and Deep Learning** (Experiments 44–53): prediction of spectrum activity and channel gain, classification of spectrum activity, modulation classification with a CNN and with classical machine learning, a deep-learning OFDM receiver, an OFDM autoencoder with a learned constellation, human activity recognition from OFDM channel estimates, and blind classification of convolutional encoders.

- **Part XV, Semantic Communications** (Experiments 54–60): semantic versus digital image transmission, SoftCast video that degrades gracefully instead of freezing, task-oriented video that sends only what a detector sees, a semantic video call that sends face landmarks instead of pixels, and deep joint source-channel coding.

Deep Radio<sup>®</sup> can also be integrated with the YESDR framework ([yesdr-standard.org](https://yesdr-standard.org)).

!!! warning "Transmitting and jamming are regulated"
    Over-the-air transmission is only permitted in bands and at power levels allowed by your national regulator, and operating a jammer is generally prohibited except by authorised agencies. Run jamming experiments only with cabled connections and attenuators or inside a shielded enclosure, and check your institution's licence before transmitting over the air.

## Editions

For a side-by-side summary of Deep Radio<sup>®</sup> and Deep Radio<sup>®</sup> Pro, see [Editions](editions.md).

## Software

The experiments run in **YESDR Studio**, the lab software installed on both units, together with GQRX, Inspectrum and Python scripts where an experiment names them: see [Introduction to YESDR Studio](yesdr-studio.md).
