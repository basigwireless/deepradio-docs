# Experiments

All 58 lab experiments of the book **Deep Radio<sup>®</sup>: Hands-On Wireless AI** by Dr. Prabhu Chandhar, in short form and grouped into the book's fifteen parts. Each page gives the aim, what you will learn, the flowgraphs and the procedure. The theory, results discussion and exercises are in the book, and the numbering here matches it.

!!! tip "Before you start"
    The experiments run in **YESDR Studio**, which is already installed on the Deep Radio<sup>®</sup> units. Start it from the applications menu, or type `yesdr-studio` in a terminal, and open the `.grc` flowgraph named in the experiment. New to YESDR Studio? Begin with [Experiment 1: Your First Flowgraph](exp01-your-first-flowgraph-from-a-test-tone-to-a-live-fm-band.md).

!!! warning "Transmit only where you are allowed to"
    Several experiments transmit over the air. Before you run them, set the centre frequency to a band your institution is permitted to use and keep the transmit gain low. In India, for example, the licence-exempt sub-GHz band is 865–867 MHz, so the 915 MHz default used in some flowgraphs may need changing. Where possible, connect the transmitter and receiver with a cable and attenuator instead of antennas. Run the jamming experiment only inside a shielded enclosure.

## Part I: Introduction to Deep Radio

*No experiments: the platform and the lab setup*

- [Introduction to Deep Radio<sup>®</sup>](../getting-started/introduction.md): the platform, its application areas and its editions
- [Lab Setup](../getting-started/lab-setup.md): network, remote login and file transfer

## Part II: Introduction to YESDR Studio

*[Introduction to YESDR Studio](../getting-started/yesdr-studio.md) and Experiments 1–2*

| No. | Experiment | Aim |
|---|---|---|
| 1 | [Your First Flowgraph: From a Test Tone to a Live FM Band](exp01-your-first-flowgraph-from-a-test-tone-to-a-live-fm-band.md) | Build and run a first flowgraph in YESDR Studio. |
| 2 | [Custom Signal-Processing Blocks in Python](exp02-custom-signal-processing-blocks-in-python.md) | Create a custom signal processing block in Python using the Embedded Python Block in YESDR Studio, and to use it to add or multiply two signals. |

## Part III: Signal Fundamentals

*Experiments 3–9*

| No. | Experiment | Aim |
|---|---|---|
| 3 | [Fundamental Signals and Orthogonality over the Air](exp03-fundamental-signals-and-orthogonality-over-the-air.md) | Transmit the fundamental signals of signal processing (the impulse, step, rectangular pulse, cosine, complex exponential and noise) over the air with the Deep Radio<sup>®</sup> Transmitter … |
| 4 | [Sampling Rate, Bandwidth and Frequency Resolution](exp04-sampling-rate-bandwidth-and-frequency-resolution.md) | Understand the relationship between the sampling rate, the observable bandwidth and the frequency resolution of a spectrum measured with the Deep Radio<sup>®</sup> Receiver. |
| 5 | [Spectrum Monitoring and Wideband Scanning (50 MHz – 6 GHz)](exp05-spectrum-monitoring-and-wideband-scanning-50-mhz-6-ghz.md) | Observe the radio spectrum with a software-defined radio, live and over wide ranges. |
| 6 | [Spectrograms and the Time–Frequency Trade-off](exp06-spectrograms-and-the-time-frequency-trade-off.md) | Display recorded IQ signals as spectrograms with Inspectrum, to understand the trade-off between time and frequency resolution, and to measure the bandwidth, duration and symbol rate of … |
| 7 | [FIR Filter Design and Analysis](exp07-fir-filter-design-and-analysis.md) | Design and analyse Finite Impulse Response (FIR) filters for RF signal processing using the FIR Filter Analyzer in the WiGuy platform. |
| 8 | [Occupied Bandwidth of a Transmitted Signal](exp08-occupied-bandwidth-of-a-transmitted-signal.md) | Generate band-limited Gaussian noise of adjustable bandwidth with the Deep Radio<sup>®</sup> Transmitter, send it in the licence-exempt band, and observe on the receiver how the occupied … |
| 9 | [Spectrogram Art: Writing Text on the Waterfall](exp09-spectrogram-art-writing-text-on-the-waterfall.md) | Write text into the radio spectrum. |

## Part IV: Channel Modeling

*Experiments 10–12*

| No. | Experiment | Aim |
|---|---|---|
| 10 | [Receiver Noise and the AWGN Channel Model](exp10-receiver-noise-and-the-awgn-channel-model.md) | Observe the noise of the Deep Radio<sup>®</sup> Receiver with no signal present, using the AWGN_RX flowgraph in YESDR Studio, and to verify the properties of the additive white Gaussian … |
| 11 | [Small-Scale Fading: Rayleigh and Rician Channels](exp11-small-scale-fading-rayleigh-and-rician-channels.md) | Transmit a test tone, either over a real radio path or through a software fading channel of known type, Doppler shift and K-factor, and to receive it with the FADING_TX and FADING_RX … |
| 12 | [Channel-Induced Intersymbol Interference](exp12-channel-induced-intersymbol-interference.md) | Transmit single rectangular pulses and pairs of pulses sent one after the other over the air, with adjustable pulse width, gap and repetition time, through an emulated channel (a … |

## Part V: Analog Communications

*Experiments 13–14*

| No. | Experiment | Aim |
|---|---|---|
| 13 | [FM Transmission and Reception](exp13-fm-transmission-and-reception.md) | Receive and demodulate commercial FM broadcast stations, to study the spectrum of the captured band before and after decimation and the demodulated broadcast signal, and to build a complete … |
| 14 | [AM Transmission and Reception](exp14-am-transmission-and-reception.md) | Amplitude-modulate an audio signal and transmit it with the Deep Radio<sup>®</sup> Transmitter, and to receive and demodulate it with the Deep Radio<sup>®</sup> Receiver, using the AM_TX … |

## Part VI: Digital Communications

*Experiments 15–23*

| No. | Experiment | Aim |
|---|---|---|
| 15 | [Matched-Filter Detection of BPSK Symbols](exp15-matched-filter-detection-of-bpsk-symbols.md) | Transmit single BPSK symbols with a chosen pulse shape from the Deep Radio<sup>®</sup> Transmitter, receive them with the Deep Radio<sup>®</sup> Source, and detect each bit with a matched … |
| 16 | [Pulse Shaping and Eye Diagrams](exp16-pulse-shaping-and-eye-diagrams.md) | Transmit a continuous stream of BPSK symbols over the air with different pulse shapes (square, sinc, raised cosine and root raised cosine), to observe intersymbol interference (ISI) at the … |
| 17 | [Carrier Recovery with the PLL and the Costas Loop](exp17-carrier-recovery-with-the-pll-and-the-costas-loop.md) | Build the two loops that every coherent receiver uses to find the carrier, a phase-locked loop (PLL) for an unmodulated carrier and a Costas loop for BPSK and QPSK, and study their lock range, noise and phase ambiguity … |
| 18 | [QPSK Link: Synchronisation and BER Measurement](exp18-qpsk-link-synchronisation-and-ber-measurement.md) | Build a complete QPSK link over the air using the standard blocks supplied with YESDR Studio. |
| 19 | [BPSK Text Link over the Air](exp19-bpsk-text-link-over-the-air.md) | Send a text file over the air with BPSK using the YESDR Studio flowgraphs `BPSK_TX.grc` and `BPSK_RX.grc`, to watch the text arrive at the receiver while it runs, to change the text while … |
| 20 | [Higher-Order QAM: 16- to 256-QAM](exp20-higher-order-qam-16-to-256-qam.md) | Send a text file over the air with quadrature amplitude modulation (QAM) of order 16, 64, 128 and 256 using the YESDR Studio flowgraphs `QAM_TX.grc` and `QAM_RX.grc`, to see how the bit … |
| 21 | [Forward Error Correction: Convolutional, Turbo, Polar and LDPC Codes](exp21-forward-error-correction-convolutional-turbo-polar-and-ldpc-codes.md) | Send a text file over a QPSK link protected by the four families of channel codes used in modern radio systems (convolutional, turbo, polar and LDPC codes) at code rates of 1/3, 1/2, 2/3 … |
| 22 | [Jamming and Link Robustness in a Shielded Test Setup](exp22-jamming-and-link-robustness-in-a-shielded-test-setup.md) | Understand how a wideband frequency-hopping jammer works, and to observe, inside a shielded enclosure, how it degrades a known test link that you set up yourself. |
| 23 | [Chirp Spread Spectrum (LoRa-Style): Decoding below the Noise](exp23-chirp-spread-spectrum-lora-style-decoding-below-the-noise.md) | Build a LoRa-style chirp spread spectrum (CSS) link, to send text messages with it at spreading factors 7 to 12, and to see how a receiver decodes packets whose power is far below the noise. |

## Part VII: Multicarrier Communications: OFDM and OTFS

*Experiments 24–29*

| No. | Experiment | Aim |
|---|---|---|
| 24 | [OFDM Fundamentals: Subcarriers, IFFT and Cyclic Prefix](exp24-ofdm-fundamentals-subcarriers-ifft-and-cyclic-prefix.md) | Generate an OFDM signal on a chosen set of subcarriers with a flowgraph built only from default YESDR Studio blocks (OFDM Carrier Allocator, inverse FFT and Cyclic Prefixer), to transmit it … |
| 25 | [OFDM Receiver: Synchronisation, Channel Estimation and Equalisation](exp25-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md) | Type a text message, send it as one OFDM frame from the Deep Radio<sup>®</sup> Transmitter, and receive and decode it with the Deep Radio<sup>®</sup> Source. |
| 26 | [Image Transmission over OFDM](exp26-image-transmission-over-ofdm.md) | Send a colour or grayscale picture of any size over the OFDM link of Experiment 25. |
| 27 | [Live Video Streaming over OFDM](exp27-live-video-streaming-over-ofdm.md) | Send live video over the OFDM link of Experiments 25 and 26, from a video file, a USB camera or a YouTube stream. |
| 28 | [OTFS: Modulation in the Delay–Doppler Domain](exp28-otfs-modulation-in-the-delay-doppler-domain.md) | Transmit coded data with OTFS (orthogonal time frequency space modulation), which places the symbols on a delay-Doppler grid instead of on subcarriers and time slots, over the same radios … |
| 29 | [Real-Time Audio Streaming over OFDM](exp29-real-time-audio-streaming-over-ofdm.md) | Send sound, from a test tone, a microphone or a sound file, over the OFDM packet link of Experiment 27, at four qualities from 8 kHz ADPCM to 48 kHz uncompressed PCM, and to play it at the … |

## Part VIII: Radar and Wireless Sensing

*Experiments 30–31*

| No. | Experiment | Aim |
|---|---|---|
| 30 | [Bistatic CW Doppler Radar](exp30-bistatic-cw-doppler-radar.md) | Build a continuous-wave (CW) Doppler radar from two separate radios, a transmitter that sends one steady tone and a receiver a few metres away, and to see people, a fan and cars move on a … |
| 31 | [Indoor Positioning by CSI Fingerprinting](exp31-indoor-positioning-by-csi-fingerprinting.md) | Locate a receiver indoors, where satellite positioning does not reach, from the radio channel itself. |

## Part IX: CDMA

*Experiment 32*

| No. | Experiment | Aim |
|---|---|---|
| 32 | [Direct-Sequence CDMA: Many Users on One Channel](exp32-direct-sequence-cdma-many-users-on-one-channel.md) | Build a direct-sequence code-division multiple-access (CDMA) downlink, in which one transmitter (the base station) sends a pilot and four users at the same time on the same frequency, and a … |

## Part X: 2G GSM

*Experiment 33*

| No. | Experiment | Aim |
|---|---|---|
| 33 | [GSM Cell Scanning and Frequency Correction](exp33-gsm-cell-scanning-and-frequency-correction.md) | Scan the GSM-900 band for active base stations, measure the frequency error of the receiver SDR from the frequency correction bursts, and list the identities of the cells received. |

## Part XI: 4G LTE

*Experiments 34–36*

| No. | Experiment | Aim |
|---|---|---|
| 34 | [LTE Cell Detection with the PSS](exp34-lte-cell-detection-with-the-pss.md) | Find an active LTE cell, view its synchronisation signals in a spectrogram, and detect its primary synchronisation signal (PSS) by correlating the received samples with Zadoff–Chu sequences. |
| 35 | [LTE Cell Search: PSS, SSS and the Physical Cell ID](exp35-lte-cell-search-pss-sss-and-the-physical-cell-id.md) | Send an LTE downlink with standard synchronisation and reference signals from the Deep Radio<sup>®</sup> Transmitter, and to find its physical cell ID, frame timing and frequency offset … |
| 36 | [LTE MIB Decoding: the Physical Broadcast Channel](exp36-lte-mib-decoding-the-physical-broadcast-channel.md) | Put a standard master information block (MIB) on the PBCH of the LTE downlink of Experiment 35, and to decode it with the Deep Radio<sup>®</sup> Receiver: the cell’s bandwidth, PHICH configuration, system frame … |

## Part XII: 5G NR

*Experiments 37–40*

| No. | Experiment | Aim |
|---|---|---|
| 37 | [5G NR Waveform Generation and Over-the-Air Transmission](exp37-5g-nr-waveform-generation-and-over-the-air-transmission.md) | Generate a 5G New Radio (NR) downlink waveform with a chosen numerology, bandwidth and resource allocation, examine it in Inspectrum, and transmit it over the air with an SDR. |
| 38 | [5G NR Resource Grid: SSB, Data and Control Channels](exp38-5g-nr-resource-grid-ssb-data-and-control-channels.md) | Build a 5G New Radio (NR) downlink signal — its resource grid, synchronisation block and data and control channels — with the Deep Radio<sup>®</sup> 5G Signal Generator, to inspect it in … |
| 39 | [5G NR Cell Search: PSS, SSS and the Physical Cell ID](exp39-5g-nr-cell-search-pss-sss-and-the-physical-cell-id.md) | Build the 5G NR downlink of Experiment 38 in YESDR Studio with the standard PSS and SSS, send it from the Deep Radio<sup>®</sup> Transmitter, and find its physical cell ID, timing and … |
| 40 | [5G NR MIB Decoding: the Physical Broadcast Channel](exp40-5g-nr-mib-decoding-the-physical-broadcast-channel.md) | Put a standard MIB on the PBCH of the 5G NR downlink of Experiment 39, and to decode it with the Deep Radio<sup>®</sup> Receiver: the system frame number, the SSB index and half frame, and where CORESET#0 and SIB1 … |

## Part XIII: Cognitive Radio

*Experiment 41*

| No. | Experiment | Aim |
|---|---|---|
| 41 | [Spectrum Sensing by Energy Detection](exp41-spectrum-sensing-by-energy-detection.md) | Decide whether a frequency band is occupied by measuring the energy of the received signal and comparing it with a threshold, using a primary-user transmitter flowgraph (ED_TX) that sends … |

## Part XIV: Machine Learning and Deep Learning

*Experiments 42–51*

| No. | Experiment | Aim |
|---|---|---|
| 42 | [Primary-User Activity Prediction with SVM, CNN and LSTM](exp42-primary-user-activity-prediction-with-svm-cnn-and-lstm.md) | Detect and predict the ON/OFF activity of a primary user with an energy detector and three machine-learning models, a support vector machine (SVM), a one-dimensional convolutional neural … |
| 43 | [Live Fading-Channel Prediction with Machine Learning](exp43-live-fading-channel-prediction-with-machine-learning.md) | Predict the received power of a fading channel a few milliseconds ahead with machine learning, live, in a YESDR Studio flowgraph. |
| 44 | [Spectrum Activity Classification with Machine Learning](exp44-spectrum-activity-classification-with-machine-learning.md) | Monitor RF spectrum activity with the Deep Radio<sup>®</sup> Transmitter, build a spectrum-activity dataset and classify wireless activities with a machine learning model. |
| 45 | [Modulation Classification with Deep Learning (CNN)](exp45-modulation-classification-with-deep-learning-cnn.md) | Identify the modulation type of received signals using a Convolutional Neural Network (CNN), covering dataset preparation, model training, evaluation and prediction. |
| 46 | [Modulation Classification with Classical Machine Learning](exp46-modulation-classification-with-classical-machine-learning.md) | Classify the seven modulations of Experiment 45 (16QAM, 64QAM, BPSK, CPFSK, GFSK, GMSK and QPSK) with five classical machine-learning classifiers (decision tree, k-nearest neighbours, naive … |
| 47 | [Modulation Classification from Spectra of Signal Powers](exp47-modulation-classification-from-spectra-of-signal-powers.md) | Classify modulations from FFT (Welch power spectrum) features with five classical classifiers, to show why the spectrum of the received signal alone cannot tell BPSK, QPSK, 16QAM and 64QAM … |
| 48 | [Deep-Learning OFDM Receiver](exp48-deep-learning-ofdm-receiver.md) | Replace the channel estimation, equalisation and demapping of an over-the-air OFDM receiver with a deep neural network (DNN), following Ye, Li and Juang (2018), and to compare the DNN … |
| 49 | [End-to-End Learned OFDM: Autoencoder Constellations](exp49-end-to-end-learned-ofdm-autoencoder-constellations.md) | Let a neural network design the transmitter as well as the receiver of the coded OFDM link of Experiment 48. |
| 50 | [Human Activity Recognition from OFDM CSI](exp50-human-activity-recognition-from-ofdm-csi.md) | Use the OFDM link of Experiments 48 and 49 as a sensor. |
| 51 | [Blind Recognition of Convolutional Codes](exp51-blind-recognition-of-convolutional-codes.md) | Find out, from the received signal alone, which of seven convolutional encoders a QPSK transmitter is using, with the YESDR Studio flowgraphs `CC_TX.grc` and `CC_RX.grc`; to measure the … |

## Part XV: Semantic Communications

*Experiments 52–58*

| No. | Experiment | Aim |
|---|---|---|
| 52 | [Semantic versus Digital Image Transmission over OFDM](exp52-semantic-versus-digital-image-transmission-over-ofdm.md) | Send the same picture over the same OFDM radio link in two ways, as ordinary digital data (bytes, CRC and QPSK) and as analog “semantic” values (the DCT of the picture placed directly on … |
| 53 | [SoftCast Video over OFDM](exp53-softcast-video-over-ofdm.md) | Send live video over the OFDM link as analog values instead of bits, in the manner of SoftCast. |
| 54 | [Task-Oriented Video: Sending Detections, Not Pixels](exp54-task-oriented-video-sending-detections-not-pixels.md) | Send, instead of the video, only what a receiver needs for its task. |
| 55 | [Semantic Video Calling: Sending Face Landmarks](exp55-semantic-video-calling-sending-face-landmarks.md) | Make a video call over the OFDM link in which the pixels of the face are not sent at all. |
| 56 | [SoftCast Image Transmission: Graceful Degradation with SNR](exp56-softcast-image-transmission-graceful-degradation-with-snr.md) | Send an image over the OFDM link in two ways and compare them as the SNR changes. |
| 57 | [Deep Joint Source–Channel Coding (Deep JSCC)](exp57-deep-joint-source-channel-coding-deep-jscc.md) | Send images with a learned encoder and decoder (deep joint source-channel coding, Deep JSCC). |
| 58 | [Task-Oriented Communication: Digit Recognition](exp58-task-oriented-communication-digit-recognition.md) | Send handwritten digits to a receiver whose task is to recognise them, not to display them. |
