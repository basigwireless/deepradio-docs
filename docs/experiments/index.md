# Experiments

The 35 lab experiments of the book **Deep Radio<sup>®</sup>: Hands-On Wireless AI** by Dr. Prabhu Chandhar, in short form. Each page gives the aim, what you will learn, the procedure and the conclusion. The full theory, derivations, results discussion and exercises are in the book, and the numbering here matches it.

!!! tip "Before you start"
    Most experiments start from the **WiGuy Launcher**: open a terminal and run `startWiGuy`.

!!! warning "Transmit only where you are allowed to"
    Several experiments transmit over the air. Before you run them, set the centre frequency to a band your institution is permitted to use and keep the transmit gain low. In India, for example, the licence-exempt sub-GHz band is 865–867 MHz, so the 915 MHz default used in some flowgraphs may need changing. Where possible, connect the transmitter and receiver with a cable and attenuator instead of antennas.

## By topic

<div class="grid cards" markdown>

-   :material-tools: **Getting started with the tools**

    ---

    - [1. Using the Embedded Python Block in Deep Radio<sup>®</sup> Forge](exp01-using-the-embedded-python-block-in-deep-radio-forge.md)
    - [4. Spectrum Analysis using GQRX](exp04-spectrum-analysis-using-gqrx.md)
    - [5. Live Spectrum Monitoring using QSpectrumAnalyzer](exp05-live-spectrum-monitoring-using-qspectrumanalyzer.md)
    - [6. Time-Frequency Analysis using Inspectrum](exp06-time-frequency-analysis-using-inspectrum.md)

-   :material-sine-wave: **Signals, sampling and filtering**

    ---

    - [2. Fundamental Signals and Orthogonality](exp02-fundamental-signals-and-orthogonality.md)
    - [3. Sampling Rate and Bandwidth Analysis](exp03-sampling-rate-and-bandwidth-analysis.md)
    - [7. FIR Filter Design and Analysis](exp07-fir-filter-design-and-analysis.md)
    - [16. Transmit Bandwidth and Occupied Spectrum](exp16-transmit-bandwidth-and-occupied-spectrum.md)

-   :material-chart-bell-curve: **Spectrum and cellular signals**

    ---

    - [8. Wideband Spectrum Scanning and Identification of Cellular Bands](exp08-wideband-spectrum-scanning-and-identification-of-cellular-bands.md)
    - [26. Decoding GSM Control Signals](exp26-decoding-gsm-control-signals.md)
    - [27. Decoding LTE Control Signals](exp27-decoding-lte-control-signals.md)
    - [30. Energy Detection-Based Spectrum Sensing](exp30-energy-detection-based-spectrum-sensing.md)

-   :material-weather-windy: **Channels and fading**

    ---

    - [9. Additive White Gaussian Noise (AWGN) Channel Modelling](exp09-additive-white-gaussian-noise-awgn-channel-modelling.md)
    - [10. Verification of the Rayleigh Fading Channel Model](exp10-verification-of-the-rayleigh-fading-channel-model.md)
    - [11. Real-Time Fading Distribution Analysis](exp11-real-time-fading-distribution-analysis.md)

-   :material-radio: **Analog modulation**

    ---

    - [12. FM Demodulation](exp12-fm-demodulation.md)
    - [13. Decoding Commercial FM Signals: PSD and Decimation](exp13-decoding-commercial-fm-signals-psd-and-decimation.md)
    - [14. AM Transmission and Reception](exp14-am-transmission-and-reception.md)
    - [15. FM Transmission and Reception](exp15-fm-transmission-and-reception.md)

-   :material-access-point: **Digital modulation and detection**

    ---

    - [17. Matched Filtering and Detection of a BPSK Symbol](exp17-matched-filtering-and-detection-of-a-bpsk-symbol.md)
    - [18. Matched Filtering and Detection of a QPSK Symbol](exp18-matched-filtering-and-detection-of-a-qpsk-symbol.md)
    - [19. Intersymbol Interference, Pulse Shaping and Eye Diagrams](exp19-intersymbol-interference-pulse-shaping-and-eye-diagrams.md)
    - [20. QPSK Over-the-Air Transmission and Reception using Default Deep Radio<sup>®</sup> Forge Blocks](exp20-qpsk-over-the-air-transmission-and-reception-using-default-deep-radio-forge-blocks.md)
    - [21. BPSK Transmission and Reception (Live Text)](exp21-bpsk-transmission-and-reception-live-text.md)
    - [22. QPSK Transmission, Reception and BER Analysis](exp22-qpsk-transmission-reception-and-ber-analysis.md)

-   :material-signal-5g: **OFDM and 5G**

    ---

    - [23. OFDM Transmission and Spectrum Analysis](exp23-ofdm-transmission-and-spectrum-analysis.md)
    - [24. OFDM Text Transmission and Reception](exp24-ofdm-text-transmission-and-reception.md)
    - [25. Semantic (Analog) versus Digital Image Transmission](exp25-semantic-analog-versus-digital-image-transmission.md)
    - [28. 5G Signal Generation and Transmission](exp28-5g-signal-generation-and-transmission.md)
    - [29. 5G NR Downlink Signal Generation](exp29-5g-nr-downlink-signal-generation.md)

-   :material-brain: **Machine learning**

    ---

    - [31. ON/OFF Activity Prediction using Machine Learning](exp31-on-off-activity-prediction-using-machine-learning.md)
    - [32. Live Channel Prediction using Machine Learning](exp32-live-channel-prediction-using-machine-learning.md)
    - [33. Over-the-Air 5G Traffic Prediction using Machine Learning](exp33-over-the-air-5g-traffic-prediction-using-machine-learning.md)
    - [34. Modulation Classification using CNN](exp34-modulation-classification-using-cnn.md)

-   :material-shield-alert-outline: **Jamming (shielded only)**

    ---

    - [35. Wideband Jamming of a Test Link](exp35-wideband-jamming-of-a-test-link.md)

</div>

## All experiments

| No. | Experiment | Aim |
|---|---|---|
| 1 | [Using the Embedded Python Block in Deep Radio<sup>®</sup> Forge](exp01-using-the-embedded-python-block-in-deep-radio-forge.md) | Create a custom signal processing block in Python using the Embedded Python Block in Deep Radio<sup>®</sup> Forge, and to use it to add or multiply two signals. |
| 2 | [Fundamental Signals and Orthogonality](exp02-fundamental-signals-and-orthogonality.md) | Transmit the fundamental signals of signal processing (the impulse, step, rectangular pulse, cosine, complex exponential and noise) over the air with the Deep Radio<sup>®</sup> Transmitter, to observe their time and frequency pictures at the receiver, and to show that orthogonal signals sent together in the same band can be separated exactly by inner products: two tones on a frequency grid of 1/*T*, and two signals sharing one carrier on the I and Q branches. |
| 3 | [Sampling Rate and Bandwidth Analysis](exp03-sampling-rate-and-bandwidth-analysis.md) | Understand the relationship between the sampling rate, the observable bandwidth and the frequency resolution of a spectrum measured with the Deep Radio<sup>®</sup> Receiver. |
| 4 | [Spectrum Analysis using GQRX](exp04-spectrum-analysis-using-gqrx.md) | Monitor the radio spectrum in real time with GQRX and a receiver SDR, to listen to broadcast signals, and to measure signal bandwidth, signal-to-noise ratio and the receiver’s frequency error. |
| 5 | [Live Spectrum Monitoring using QSpectrumAnalyzer](exp05-live-spectrum-monitoring-using-qspectrumanalyzer.md) | Monitor wide bands of the radio spectrum in real time with QSpectrumAnalyzer, to identify the signals present, and to study how the bin size, gain, crop, averaging and peak-hold settings affect the measurement. |
| 6 | [Time-Frequency Analysis using Inspectrum](exp06-time-frequency-analysis-using-inspectrum.md) | Display recorded IQ signals as spectrograms with Inspectrum, to understand the trade-off between time and frequency resolution, and to measure the bandwidth, duration and symbol rate of real signals. |
| 7 | [FIR Filter Design and Analysis](exp07-fir-filter-design-and-analysis.md) | Design and analyse Finite Impulse Response (FIR) filters for RF signal processing using the FIR Filter Analyzer in the WiGuy platform. |
| 8 | [Wideband Spectrum Scanning and Identification of Cellular Bands](exp08-wideband-spectrum-scanning-and-identification-of-cellular-bands.md) | Scan the radio spectrum from 50 MHz to 3.8 GHz with the Deep Radio<sup>®</sup> Source in Deep Radio<sup>®</sup> Forge, and to identify the active 2G, 4G, 5G and Wi-Fi (WLAN) bands by comparing the measured spectrum with the band allotment in India and with the information shown by a smartphone app. |
| 9 | [Additive White Gaussian Noise (AWGN) Channel Modelling](exp09-additive-white-gaussian-noise-awgn-channel-modelling.md) | Capture the noise of the Deep Radio<sup>®</sup> Receiver with no signal present, and to verify the properties of the additive white Gaussian noise (AWGN) channel model: a Gaussian amplitude distribution, a flat power spectrum and an autocorrelation that is zero for every non-zero time offset. |
| 10 | [Verification of the Rayleigh Fading Channel Model](exp10-verification-of-the-rayleigh-fading-channel-model.md) | Capture real signals from a cellular base station with the receiver SDR and compare the distribution and autocorrelation of the received envelope with the Rayleigh fading model. |
| 11 | [Real-Time Fading Distribution Analysis](exp11-real-time-fading-distribution-analysis.md) | Capture a signal with the Deep Radio<sup>®</sup> Source in Deep Radio<sup>®</sup> Forge and classify its small-scale fading in real time as Rayleigh or Rician, estimating the Rician K-factor and the Nakagami-m parameter from the amplitude distribution, and relating it to the channel autocorrelation and coherence time. |
| 12 | [FM Demodulation](exp12-fm-demodulation.md) | Receive and demodulate an FM signal using the receiver SDR and analyse the recovered audio with the FM Demodulator tool in the WiGuy platform. |
| 13 | [Decoding Commercial FM Signals: PSD and Decimation](exp13-decoding-commercial-fm-signals-psd-and-decimation.md) | Capture a commercial FM broadcast station, examine its power spectral density (PSD) before and after decimation, and demodulate it to an audio file with Python. |
| 14 | [AM Transmission and Reception](exp14-am-transmission-and-reception.md) | Transmit an audio file using Amplitude Modulation (AM) and receive it with GQRX. |
| 15 | [FM Transmission and Reception](exp15-fm-transmission-and-reception.md) | Frequency-modulate an audio file in Deep Radio<sup>®</sup> Forge and transmit it with the Deep Radio<sup>®</sup> Transmitter, and to receive and demodulate it both with GQRX and with a Deep Radio<sup>®</sup> Forge receiver using the Deep Radio<sup>®</sup> Receiver. |
| 16 | [Transmit Bandwidth and Occupied Spectrum](exp16-transmit-bandwidth-and-occupied-spectrum.md) | Generate band-limited Gaussian noise of adjustable bandwidth with the Deep Radio<sup>®</sup> Transmitter, send it in the licence-exempt band, and observe on the receiver how the occupied bandwidth of the transmitted signal follows the signal-bandwidth control. |
| 17 | [Matched Filtering and Detection of a BPSK Symbol](exp17-matched-filtering-and-detection-of-a-bpsk-symbol.md) | Transmit single BPSK symbols with a chosen pulse shape from the Deep Radio<sup>®</sup> Transmitter, receive them with the Deep Radio<sup>®</sup> Source, and detect each bit with a matched filter, a pilot-based phase reference and a sign decision, observing how the choice of receive filter affects the signal-to-noise ratio at the sampling instant. |
| 18 | [Matched Filtering and Detection of a QPSK Symbol](exp18-matched-filtering-and-detection-of-a-qpsk-symbol.md) | Transmit single QPSK symbols from the Deep Radio<sup>®</sup> Transmitter, receive them with the Deep Radio<sup>®</sup> Source, and detect the two bits of each symbol with a matched filter and a pair of pilot symbols that measure both the carrier phase and the residual frequency offset. |
| 19 | [Intersymbol Interference, Pulse Shaping and Eye Diagrams](exp19-intersymbol-interference-pulse-shaping-and-eye-diagrams.md) | Transmit a continuous stream of BPSK symbols over the air with different pulse shapes (square, sinc, raised cosine and root raised cosine), to observe intersymbol interference (ISI) at the receiver with eye diagrams, and to measure how the pulse shape, the roll-off factor, the receive filter, a band-limiting channel and a multipath echo affect the eye opening, the occupied bandwidth and the bit error rate. |
| 20 | [QPSK Over-the-Air Transmission and Reception using Default Deep Radio<sup>®</sup> Forge Blocks](exp20-qpsk-over-the-air-transmission-and-reception-using-default-deep-radio-forge-blocks.md) | Build a complete QPSK link over the air using the standard blocks supplied with Deep Radio<sup>®</sup> Forge: to transmit a repeating text pattern with the Deep Radio<sup>®</sup> Transmitter, to receive it with the Deep Radio<sup>®</sup> Receiver, to recover the carrier frequency, symbol timing and phase, and to check the received bits against the transmitted ones. |
| 21 | [BPSK Transmission and Reception (Live Text)](exp21-bpsk-transmission-and-reception-live-text.md) | Transmit text messages live over a BPSK link and decode them at the receiver. |
| 22 | [QPSK Transmission, Reception and BER Analysis](exp22-qpsk-transmission-reception-and-ber-analysis.md) | Transmit and receive QPSK-modulated signals, observe the decoded data and analyse the Bit Error Rate (BER) using the QPSK Receiver tool in the WiGuy platform. |
| 23 | [OFDM Transmission and Spectrum Analysis](exp23-ofdm-transmission-and-spectrum-analysis.md) | Generate an OFDM signal with a chosen set of active subcarriers using the Deep Radio<sup>®</sup> OFDM Transmitter program, transmit it over the air, and verify the frequencies of the enabled subcarriers with GQRX at the receiver. |
| 24 | [OFDM Text Transmission and Reception](exp24-ofdm-text-transmission-and-reception.md) | Type a text message, send it as one OFDM frame from the Deep Radio<sup>®</sup> Transmitter, and receive and decode it with the Deep Radio<sup>®</sup> Source: finding the frame, removing the frequency offset, measuring and equalising the channel on every subcarrier, and turning the QPSK decisions back into text. |
| 25 | [Semantic (Analog) versus Digital Image Transmission](exp25-semantic-analog-versus-digital-image-transmission.md) | Send the same picture over the same OFDM radio link in two ways, as ordinary digital data (bytes, CRC and QPSK) and as analog “semantic” values (the DCT of the picture placed directly on the subcarriers, with no bits), and to compare what the receiver shows as the channel gets worse or packets are lost. |
| 26 | [Decoding GSM Control Signals](exp26-decoding-gsm-control-signals.md) | Scan the GSM-900 band for active base stations, measure the frequency error of the receiver SDR from the frequency correction bursts, and list the identities of the cells received. |
| 27 | [Decoding LTE Control Signals](exp27-decoding-lte-control-signals.md) | Find an active LTE cell, view its synchronisation signals in a spectrogram, and detect its primary synchronisation signal (PSS) by correlating the received samples with Zadoff–Chu sequences. |
| 28 | [5G Signal Generation and Transmission](exp28-5g-signal-generation-and-transmission.md) | Generate a 5G New Radio (NR) downlink waveform with a chosen numerology, bandwidth and resource allocation, examine it in Inspectrum, and transmit it over the air with an SDR. |
| 29 | [5G NR Downlink Signal Generation](exp29-5g-nr-downlink-signal-generation.md) | Build a 5G New Radio (NR) downlink signal — its resource grid, synchronisation block and data and control channels — with the Deep Radio<sup>®</sup> 5G Signal Generator, to inspect it in the time and frequency domains, and to save it for transmission over the air. |
| 30 | [Energy Detection-Based Spectrum Sensing](exp30-energy-detection-based-spectrum-sensing.md) | Decide whether a frequency band is occupied by measuring the energy of the received signal with the receiver SDR and comparing it with a threshold. |
| 31 | [ON/OFF Activity Prediction using Machine Learning](exp31-on-off-activity-prediction-using-machine-learning.md) | Detect and predict ON/OFF channel activity using machine learning models (LSTM, CNN and SVM) in the WiGuy platform. |
| 32 | [Live Channel Prediction using Machine Learning](exp32-live-channel-prediction-using-machine-learning.md) | Predict the wireless channel in real time using machine learning on live signals captured with the receiver SDR. |
| 33 | [Over-the-Air 5G Traffic Prediction using Machine Learning](exp33-over-the-air-5g-traffic-prediction-using-machine-learning.md) | Monitor RF spectrum activity with the Deep Radio<sup>®</sup> Transmitter, build a spectrum-activity dataset and classify wireless activities with a machine learning model. |
| 34 | [Modulation Classification using CNN](exp34-modulation-classification-using-cnn.md) | Identify the modulation type of received signals using a Convolutional Neural Network (CNN), covering dataset preparation, model training, evaluation and prediction. |
| 35 | [Wideband Jamming of a Test Link](exp35-wideband-jamming-of-a-test-link.md) | Understand how a wideband frequency-hopping jammer works, and to observe, inside a shielded enclosure, how it degrades a known test link that you set up yourself. |
