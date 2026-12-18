# Experiments

All 60 lab experiments of the book **Deep Radio<sup>®</sup>: Hands-On Wireless AI** by Dr. Prabhu Chandhar, in short form and grouped into the book's fifteen parts. Each page gives the aim, what you will learn, the flowgraphs and the procedure. The theory, results discussion and exercises are in the book, and the numbering here matches it.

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

*Experiments 15–24*

| No. | Experiment | Aim |
|---|---|---|
| 15 | [Matched-Filter Detection of BPSK Symbols](exp15-matched-filter-detection-of-bpsk-symbols.md) | Transmit single BPSK symbols with a chosen pulse shape from the Deep Radio<sup>®</sup> Transmitter, receive them with the Deep Radio<sup>®</sup> Source, and detect each bit with a matched … |
| 16 | [Pulse Shaping and Eye Diagrams](exp16-pulse-shaping-and-eye-diagrams.md) | Transmit a continuous stream of BPSK symbols over the air with different pulse shapes (square, sinc, raised cosine and root raised cosine), to observe intersymbol interference (ISI) at the … |
| 17 | [Carrier Recovery with the PLL and the Costas Loop](exp17-carrier-recovery-with-the-pll-and-the-costas-loop.md) | Build the two loops that every coherent receiver uses to find the carrier, a phase-locked loop (PLL) for an unmodulated carrier and a Costas loop for BPSK and QPSK, and study their lock range, noise and phase ambiguity … |
| 18 | [Symbol Timing Recovery with the Polyphase Clock Sync](exp18-symbol-timing-recovery-with-the-polyphase-clock-sync.md) | Recover the symbol timing of BPSK or QPSK with the Polyphase Clock Sync: why each symbol must be sampled at the centre of its eye, and how the loop follows the clock offset between two radios … |
| 19 | [QPSK Link: Synchronisation and BER Measurement](exp19-qpsk-link-synchronisation-and-ber-measurement.md) | Build a complete QPSK link over the air using the standard blocks supplied with YESDR Studio. |
| 20 | [BPSK Text Link over the Air](exp20-bpsk-text-link-over-the-air.md) | Send a text file over the air with BPSK using the YESDR Studio flowgraphs `BPSK_TX.grc` and `BPSK_RX.grc`, to watch the text arrive at the receiver while it runs, to change the text while … |
| 21 | [Higher-Order QAM: 16- to 256-QAM](exp21-higher-order-qam-16-to-256-qam.md) | Send a text file over the air with quadrature amplitude modulation (QAM) of order 16, 64, 128 and 256 using the YESDR Studio flowgraphs `QAM_TX.grc` and `QAM_RX.grc`, to see how the bit … |
| 22 | [Forward Error Correction: Convolutional, Turbo, Polar and LDPC Codes](exp22-forward-error-correction-convolutional-turbo-polar-and-ldpc-codes.md) | Send a text file over a QPSK link protected by the four families of channel codes used in modern radio systems (convolutional, turbo, polar and LDPC codes) at code rates of 1/3, 1/2, 2/3 … |
| 23 | [Jamming and Link Robustness in a Shielded Test Setup](exp23-jamming-and-link-robustness-in-a-shielded-test-setup.md) | Understand how a wideband frequency-hopping jammer works, and to observe, inside a shielded enclosure, how it degrades a known test link that you set up yourself. |
| 24 | [Chirp Spread Spectrum (LoRa-Style): Decoding below the Noise](exp24-chirp-spread-spectrum-lora-style-decoding-below-the-noise.md) | Build a LoRa-style chirp spread spectrum (CSS) link, to send text messages with it at spreading factors 7 to 12, and to see how a receiver decodes packets whose power is far below the noise. |

## Part VII: Multicarrier Communications: OFDM and OTFS

*Experiments 25–30*

| No. | Experiment | Aim |
|---|---|---|
| 25 | [OFDM Fundamentals: Subcarriers, IFFT and Cyclic Prefix](exp25-ofdm-fundamentals-subcarriers-ifft-and-cyclic-prefix.md) | Generate an OFDM signal on a chosen set of subcarriers with a flowgraph built only from default YESDR Studio blocks (OFDM Carrier Allocator, inverse FFT and Cyclic Prefixer), to transmit it … |
| 26 | [OFDM Receiver: Synchronisation, Channel Estimation and Equalisation](exp26-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md) | Type a text message, send it as one OFDM frame from the Deep Radio<sup>®</sup> Transmitter, and receive and decode it with the Deep Radio<sup>®</sup> Source. |
| 27 | [Image Transmission over OFDM](exp27-image-transmission-over-ofdm.md) | Send a colour or grayscale picture of any size over the OFDM link of Experiment 26. |
| 28 | [Live Video Streaming over OFDM](exp28-live-video-streaming-over-ofdm.md) | Send live video over the OFDM link of Experiments 26 and 27, from a video file, a USB camera or a YouTube stream. |
| 29 | [OTFS: Modulation in the Delay–Doppler Domain](exp29-otfs-modulation-in-the-delay-doppler-domain.md) | Transmit coded data with OTFS (orthogonal time frequency space modulation), which places the symbols on a delay-Doppler grid instead of on subcarriers and time slots, over the same radios … |
| 30 | [Real-Time Audio Streaming over OFDM](exp30-real-time-audio-streaming-over-ofdm.md) | Send sound, from a test tone, a microphone or a sound file, over the OFDM packet link of Experiment 28, at four qualities from 8 kHz ADPCM to 48 kHz uncompressed PCM, and to play it at the … |

## Part VIII: Radar and Wireless Sensing

*Experiments 31–32*

| No. | Experiment | Aim |
|---|---|---|
| 31 | [Bistatic CW Doppler Radar](exp31-bistatic-cw-doppler-radar.md) | Build a continuous-wave (CW) Doppler radar from two separate radios, a transmitter that sends one steady tone and a receiver a few metres away, and to see people, a fan and cars move on a … |
| 32 | [Indoor Positioning by CSI Fingerprinting](exp32-indoor-positioning-by-csi-fingerprinting.md) | Locate a receiver indoors, where satellite positioning does not reach, from the radio channel itself. |

## Part IX: Spread Spectrum: CDMA and Frequency Hopping

*Experiments 33–34*

| No. | Experiment | Aim |
|---|---|---|
| 33 | [Direct-Sequence CDMA: Many Users on One Channel](exp33-direct-sequence-cdma-many-users-on-one-channel.md) | Build a direct-sequence code-division multiple-access (CDMA) downlink, in which one transmitter (the base station) sends a pilot and four users at the same time on the same frequency, and a … |
| 34 | [Frequency-Hopping Spread Spectrum](exp34-frequency-hopping-spread-spectrum.md) | Build a frequency-hopping link that jumps between 16 channels in a pattern set by a key, and see how hopping resists a narrowband interferer and lets users with different keys share the band … |

## Part X: 2G GSM

*Experiment 35*

| No. | Experiment | Aim |
|---|---|---|
| 35 | [GSM Cell Scanning and Frequency Correction](exp35-gsm-cell-scanning-and-frequency-correction.md) | Scan the GSM-900 band for active base stations, measure the frequency error of the receiver SDR from the frequency correction bursts, and list the identities of the cells received. |

## Part XI: 4G LTE

*Experiments 36–38*

| No. | Experiment | Aim |
|---|---|---|
| 36 | [LTE Cell Detection with the PSS](exp36-lte-cell-detection-with-the-pss.md) | Find an active LTE cell, view its synchronisation signals in a spectrogram, and detect its primary synchronisation signal (PSS) by correlating the received samples with Zadoff–Chu sequences. |
| 37 | [LTE Cell Search: PSS, SSS and the Physical Cell ID](exp37-lte-cell-search-pss-sss-and-the-physical-cell-id.md) | Send an LTE downlink with standard synchronisation and reference signals from the Deep Radio<sup>®</sup> Transmitter, and to find its physical cell ID, frame timing and frequency offset … |
| 38 | [LTE MIB Decoding: the Physical Broadcast Channel](exp38-lte-mib-decoding-the-physical-broadcast-channel.md) | Put a standard master information block (MIB) on the PBCH of the LTE downlink of Experiment 37, and to decode it with the Deep Radio<sup>®</sup> Receiver: the cell’s bandwidth, PHICH configuration, system frame … |

## Part XII: 5G NR

*Experiments 39–42*

| No. | Experiment | Aim |
|---|---|---|
| 39 | [5G NR Waveform Generation and Over-the-Air Transmission](exp39-5g-nr-waveform-generation-and-over-the-air-transmission.md) | Generate a 5G New Radio (NR) downlink waveform with a chosen numerology, bandwidth and resource allocation, examine it in Inspectrum, and transmit it over the air with an SDR. |
| 40 | [5G NR Resource Grid: SSB, Data and Control Channels](exp40-5g-nr-resource-grid-ssb-data-and-control-channels.md) | Build a 5G New Radio (NR) downlink signal — its resource grid, synchronisation block and data and control channels — with the Deep Radio<sup>®</sup> 5G Signal Generator, to inspect it in … |
| 41 | [5G NR Cell Search: PSS, SSS and the Physical Cell ID](exp41-5g-nr-cell-search-pss-sss-and-the-physical-cell-id.md) | Build the 5G NR downlink of Experiment 40 in YESDR Studio with the standard PSS and SSS, send it from the Deep Radio<sup>®</sup> Transmitter, and find its physical cell ID, timing and … |
| 42 | [5G NR MIB Decoding: the Physical Broadcast Channel](exp42-5g-nr-mib-decoding-the-physical-broadcast-channel.md) | Put a standard MIB on the PBCH of the 5G NR downlink of Experiment 41, and to decode it with the Deep Radio<sup>®</sup> Receiver: the system frame number, the SSB index and half frame, and where CORESET#0 and SIB1 … |

## Part XIII: Cognitive Radio

*Experiment 43*

| No. | Experiment | Aim |
|---|---|---|
| 43 | [Spectrum Sensing by Energy Detection](exp43-spectrum-sensing-by-energy-detection.md) | Decide whether a frequency band is occupied by measuring the energy of the received signal and comparing it with a threshold, using a primary-user transmitter flowgraph (ED_TX) that sends … |

## Part XIV: Machine Learning and Deep Learning

*Experiments 44–53*

| No. | Experiment | Aim |
|---|---|---|
| 44 | [Primary-User Activity Prediction with SVM, CNN and LSTM](exp44-primary-user-activity-prediction-with-svm-cnn-and-lstm.md) | Detect and predict the ON/OFF activity of a primary user with an energy detector and three machine-learning models, a support vector machine (SVM), a one-dimensional convolutional neural … |
| 45 | [Live Fading-Channel Prediction with Machine Learning](exp45-live-fading-channel-prediction-with-machine-learning.md) | Predict the received power of a fading channel a few milliseconds ahead with machine learning, live, in a YESDR Studio flowgraph. |
| 46 | [Spectrum Activity Classification with Machine Learning](exp46-spectrum-activity-classification-with-machine-learning.md) | Monitor RF spectrum activity with the Deep Radio<sup>®</sup> Transmitter, build a spectrum-activity dataset and classify wireless activities with a machine learning model. |
| 47 | [Modulation Classification with Deep Learning (CNN)](exp47-modulation-classification-with-deep-learning-cnn.md) | Identify the modulation type of received signals using a Convolutional Neural Network (CNN), covering dataset preparation, model training, evaluation and prediction. |
| 48 | [Modulation Classification with Classical Machine Learning](exp48-modulation-classification-with-classical-machine-learning.md) | Classify the seven modulations of Experiment 47 (16QAM, 64QAM, BPSK, CPFSK, GFSK, GMSK and QPSK) with five classical machine-learning classifiers (decision tree, k-nearest neighbours, naive … |
| 49 | [Modulation Classification from Spectra of Signal Powers](exp49-modulation-classification-from-spectra-of-signal-powers.md) | Classify modulations from FFT (Welch power spectrum) features with five classical classifiers, to show why the spectrum of the received signal alone cannot tell BPSK, QPSK, 16QAM and 64QAM … |
| 50 | [Deep-Learning OFDM Receiver](exp50-deep-learning-ofdm-receiver.md) | Replace the channel estimation, equalisation and demapping of an over-the-air OFDM receiver with a deep neural network (DNN), following Ye, Li and Juang (2018), and to compare the DNN … |
| 51 | [End-to-End Learned OFDM: Autoencoder Constellations](exp51-end-to-end-learned-ofdm-autoencoder-constellations.md) | Let a neural network design the transmitter as well as the receiver of the coded OFDM link of Experiment 50. |
| 52 | [Human Activity Recognition from OFDM CSI](exp52-human-activity-recognition-from-ofdm-csi.md) | Use the OFDM link of Experiments 50 and 51 as a sensor. |
| 53 | [Blind Recognition of Convolutional Codes](exp53-blind-recognition-of-convolutional-codes.md) | Find out, from the received signal alone, which of seven convolutional encoders a QPSK transmitter is using, with the YESDR Studio flowgraphs `CC_TX.grc` and `CC_RX.grc`; to measure the … |

## Part XV: Semantic Communications

*Experiments 54–60*

| No. | Experiment | Aim |
|---|---|---|
| 54 | [Semantic versus Digital Image Transmission over OFDM](exp54-semantic-versus-digital-image-transmission-over-ofdm.md) | Send the same picture over the same OFDM radio link in two ways, as ordinary digital data (bytes, CRC and QPSK) and as analog “semantic” values (the DCT of the picture placed directly on … |
| 55 | [SoftCast Video over OFDM](exp55-softcast-video-over-ofdm.md) | Send live video over the OFDM link as analog values instead of bits, in the manner of SoftCast. |
| 56 | [Task-Oriented Video: Sending Detections, Not Pixels](exp56-task-oriented-video-sending-detections-not-pixels.md) | Send, instead of the video, only what a receiver needs for its task. |
| 57 | [Semantic Video Calling: Sending Face Landmarks](exp57-semantic-video-calling-sending-face-landmarks.md) | Make a video call over the OFDM link in which the pixels of the face are not sent at all. |
| 58 | [SoftCast Image Transmission: Graceful Degradation with SNR](exp58-softcast-image-transmission-graceful-degradation-with-snr.md) | Send an image over the OFDM link in two ways and compare them as the SNR changes. |
| 59 | [Deep Joint Source–Channel Coding (Deep JSCC)](exp59-deep-joint-source-channel-coding-deep-jscc.md) | Send images with a learned encoder and decoder (deep joint source-channel coding, Deep JSCC). |
| 60 | [Task-Oriented Communication: Digit Recognition](exp60-task-oriented-communication-digit-recognition.md) | Send handwritten digits to a receiver whose task is to recognise them, not to display them. |
