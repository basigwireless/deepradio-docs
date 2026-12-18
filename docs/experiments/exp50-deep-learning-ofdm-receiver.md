# Experiment 50: Deep-Learning OFDM Receiver

!!! info "From the book"
    Part XIV, Machine Learning and Deep Learning. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To replace the channel estimation, equalisation and demapping of an over-the-air OFDM receiver with a deep neural network (DNN), following Ye, Li and Juang (2018), and to compare the DNN receiver with the classical least-squares (LS) receiver on the same live frames, uncoded and with channel coding. The network is trained offline on simulated frames, used live without further training, and then fine-tuned on frames recorded from the Deep Radio<sup>®</sup> link.

## What you will learn

-   How a classical OFDM receiver estimates the channel and detects symbols, and where it loses performance on real hardware

-   How a neural network can learn the channel and the detection together, and output bit probabilities directly

-   How the network’s outputs become log-likelihood ratios (LLRs) for a channel decoder

-   How training data is generated: the same waveform as the transmitter, through randomly drawn channels and hardware impairments

-   How to fine-tune a trained network on recorded over-the-air frames, and how to test it fairly

-   How to compare two receivers by bit error rate (BER) and frame error rate (FER)

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver (the Deep Radio<sup>®</sup> Source), with antennas or a cable and a 30–40 dB attenuator. **Software:** YESDR Studio with the Deep Radio<sup>®</sup> blocks; the flowgraphs `OFDM_TX_coded_v4.grc` and `OFDM_RX_coded_dnn.grc`; the trained weights `dnn_ofdm_rx.npz`; and the scripts `train_dnn_ofdm.py` and `finetune_dnn_ota.py`, which need only Python and NumPy. Experiments [23](exp25-ofdm-fundamentals-subcarriers-ifft-and-cyclic-prefix.md) and [24](exp26-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md) (OFDM) and 30 (deep learning) should be done first.

## The flowgraphs

**Transmitter (OFDM_TX_coded_v4):** the coded OFDM transmitter, with controls for the modulation, the code family and rate, the payload (text or PRBS test pattern) and single or continuous frames. Typing a message and pressing Enter sends it at once. The transmitter is the same for both receivers.

**Receiver (OFDM_RX_coded_dnn):** the coded OFDM receiver with three additions:

| **Control**                                 | **Meaning**                                                                                                                                                                                            |
|:--------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Receiver (Classical / DNN)                  | Selects the receiver path while running. The BER and FER counters restart when it changes, and frames decoded by the DNN are marked “\[DNN receiver\]”.                                                |
| `dnn_model` (variable)                      | File name of the network weights, `dnn_ofdm_rx.npz` by default, kept in the same folder as the flowgraph. If the file is missing, every frame goes to the classical receiver and a message is printed. |
| Record frames for over-the-air DNN training | While ticked, every detected frame is saved with the transmitted bits to `ota_capture_<date>_<time>.npz`.                                                                                              |

The BER reference follows the transmitter: in text mode it is taken from the first frame with a correct CRC; in PRBS mode it is the known pattern. The SNR reading in DNN mode is measured from the two preamble copies, so it is not directly comparable with the classical receiver’s reading, which is measured from the constellation.

**Transmitting legally.** As in [Experiment 8](exp08-occupied-bandwidth-of-a-transmitted-signal.md), use the 865–867 MHz band at low power, or a cable with a 30–40 dB attenuator.

## Procedure

### Part A: Run both receivers

1.  Copy `dnn_ofdm_rx.npz` into the folder of `OFDM_RX_coded_dnn.grc`. Open both flowgraphs and correct the frequency offset as in [Experiment 26](exp26-ofdm-receiver-synchronisation-channel-estimation-and-equalisation.md).

2.  Set QPSK, convolutional code rate 1/2 and continuous mode on both. Type a message at the transmitter and press Enter.

3.  With the Receiver switch on **Classical**, check that the text is decoded with a correct CRC. Switch to **DNN** and check that the text is still decoded and marked “\[DNN receiver\]”.

### Part B: Uncoded BER, classical against DNN

1.  Set the payload to **PRBS test pattern** and the code to **none** on both flowgraphs, and the BER reference at the receiver to the PRBS pattern.

2.  For QPSK, lower the transmit gain (or add attenuation) in steps so that the BER ranges from about 10^−1^ to 10^−4^. At each step record the SNR and the BER with the classical receiver, then with the DNN, each over at least 100 frames.

3.  Repeat for 16-QAM and 64-QAM. Plot BER against transmit gain for both receivers, one graph per modulation.

### Part C: With channel coding

1.  Choose a gain at which the uncoded QPSK BER is about 10^−2^. Set convolutional rate 1/2 and compare the BER after decoding and the FER of the two receivers.

2.  Repeat with 16-QAM and LDPC rate 1/2 at a gain where some frames fail. Does the better soft information of one receiver show up as fewer frame errors?

### Part D: Fine-tune on your own link

1.  Choose one modulation (for example 16-QAM), PRBS payload, no coding, continuous mode.

2.  At the receiver, tick **Record frames for over-the-air DNN training** for a few minutes. While it records, change the gain and move the antennas so that different conditions are captured; aim for at least 500 frames, mostly at gains where an error floor is seen.

3.  Put `train_dnn_ofdm.py`, `dnn_ofdm_rx.npz` and the recordings in one folder and run:

```bash
$ python3 finetune_dnn_ota.py ota_capture_*.npz
```

1.  Note the test BER the script prints for the classical receiver and for the DNN before and after fine-tuning. Set `dnn_model` to the new `dnn_ofdm_rx_ota.npz` and repeat Part B for that modulation.

## Conclusion

A neural network trained only on simulated frames replaced the channel estimator, equaliser and demapper of an over-the-air OFDM receiver, worked with all four modulations and with the channel decoders through its bit probabilities, and was compared live with the classical LS receiver on the same frames. Its advantage comes from learning effects that the simple channel model ignores, and its weakness is channels outside its training data, which over-the-air fine-tuning on recorded frames reduces.
