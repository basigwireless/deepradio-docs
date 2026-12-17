# Experiment 48: End-to-End Learned OFDM: Autoencoder Constellations

!!! info "From the book"
    Part XIV, Machine Learning and Deep Learning. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To let a neural network design the transmitter as well as the receiver of the coded OFDM link of [Experiment 47](exp47-deep-learning-ofdm-receiver.md): the constellation points and the DNN receiver are trained together, end to end, through a model of the over-the-air channel, and the learned link is compared with Gray QAM and the classical and DNN receivers, in simulation and over the air.

## What you will learn

-   How a whole link (transmitter, channel and receiver) can be seen as one neural network, an **autoencoder**, and trained to reproduce its input bits

-   How a constellation can be a set of trainable numbers, and what the cross-entropy loss on the bits has to do with the rate a link can carry

-   Why the channel must be differentiable to train the transmitter, and why over the air only the receiver can be fine-tuned

-   How to compare a learned link with a standard one fairly: same bits, same channels, same receiver structure

-   Where end-to-end learning gains and where it cannot: shaping gain, channel estimation errors and the power amplifier in OFDM

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver (the Deep Radio<sup>®</sup> Source), with antennas or a cable and a 30–40 dB attenuator; Parts A and B need no radio. **Software:** YESDR Studio with the flowgraphs `AE_OFDM_TX.grc`, `AE_OFDM_RX.grc` and `AE_OFDM_SIM.grc`; the files `ae_ofdm.npz` (trained autoencoder) and `dnn_ofdm_rx.npz` (the receiver of [Experiment 47](exp47-deep-learning-ofdm-receiver.md)); the scripts `train_autoencoder_ofdm.py` (needs TensorFlow), `finetune_ae_ota.py`, `train_dnn_ofdm.py` and `finetune_dnn_ota.py`. All are in the `flowgraphs` folder. [Experiment 47](exp47-deep-learning-ofdm-receiver.md) is the background: read it first.

## The flowgraphs

The three flowgraphs are those of [Experiment 47](exp47-deep-learning-ofdm-receiver.md) with one new control, **Constellation**, on both sides (Table 48.2). With **Standard** they behave exactly as in [Experiment 47](exp47-deep-learning-ofdm-receiver.md).

**Table 48.2: Flowgraphs, files and new controls**

| **Flowgraph, file or control** | **Meaning**                                                                                                                                                                                                                                                                |
|:-------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `AE_OFDM_TX.grc`               | The coded OFDM transmitter of [Experiment 47](exp47-deep-learning-ofdm-receiver.md). Its Symbol mapper sends either Gray QAM or the learned points of `ae_ofdm.npz`                                                                                                                                                |
| `AE_OFDM_RX.grc`               | The receiver of [Experiment 47](exp47-deep-learning-ofdm-receiver.md): classical (LS channel estimate, one-tap equaliser, soft demapper) or DNN. With the learned constellation the soft demapper uses the learned points, and the DNN receiver uses the network trained with them                                 |
| `AE_OFDM_SIM.grc`              | Transmitter and receiver in one flowgraph, joined by the OTA Channel Emulator: noise only, or a new random channel every 1 ms with the impairments of the training (power amplifier, multipath, timing and frequency offset, phase noise, IQ imbalance), at the chosen SNR |
| Constellation (TX and RX)      | Standard (Gray QAM) or Learned (autoencoder). Must be the same at both ends; the BER and FER counters restart when it changes, and decoded frames are marked \[learned constellation\] or \[autoencoder: learned constellation + DNN\]                                     |
| `ae_model` (variable)          | The autoencoder file, `ae_ofdm.npz`: learned points and receiver networks for 16 points (16-QAM setting) and 64 points (64-QAM setting). BPSK and QPSK have no learned version and stay standard                                                                           |
| `train_autoencoder_ofdm.py`    | Trains an autoencoder (Table 48.1) and writes `ae_ofdm.npz`. Options: `- -bits 4` or `6`, `- -init qam` or `random`                                                                                                                                                        |
| `finetune_ae_ota.py`           | Fine-tunes the autoencoder’s receiver on recorded frames (the recorder now notes which constellation was sent)                                                                                                                                                             |

The modulation setting gives the number of bits per subcarrier (4 for the 16-QAM setting, 6 for 64-QAM); the constellation setting decides which points carry them. Frame lengths, codes and text capacity are therefore the same for both constellations.

**Transmitting legally.** Use the 865–867 MHz band at low power, or a cable with a 30–40 dB attenuator.

## Procedure

### Part A: The learned constellation (no radio)

1.  Look at Figure 48.1 and at the points in `ae_ofdm.npz`:

```bash
$ python3 -c "import numpy as np; print(np.round(np.load('ae_ofdm.npz')['points_m2'], 3))"
```

1.  Compare the learned points with 16-QAM (±0.316 and ±0.949 on each axis). Which points moved, and in which direction? Is the labelling still Gray (neighbours differ in one bit)?

2.  Optional (TensorFlow needed, about 10 minutes): train your own, from random points, and compare:

```bash
$ python3 train_autoencoder_ofdm.py --init random --out ae_random.npz
```

### Part B: Four receivers in simulation (AE_OFDM_SIM)

1.  Open `AE_OFDM_SIM.grc`. Set 16-QAM, Uncoded, Payload **PRBS test pattern**, Channel **Over-the-air impairments**.

2.  For SNR = 10, 14, 18 and 22 dB, record the BER of the four combinations of Constellation (Standard, Learned) and Receiver (Classical, DNN). Wait for at least 200 frames each, and press Reset after every change of the SNR.

3.  Repeat with Channel **Noise only**. In which channel does the learned constellation help more?

4.  Set LDPC rate 1/2 and Payload **Text message**. At the SNR where about one frame in ten fails with Standard + DNN, compare the frame error rate with Learned + DNN.

### Part C: Over the air (AE_OFDM_TX and AE_OFDM_RX)

1.  Run `AE_OFDM_TX.grc` and `AE_OFDM_RX.grc` as in [Experiment 47](exp47-deep-learning-ofdm-receiver.md) (866 MHz, continuous mode, frequency offset corrected). Put `ae_ofdm.npz` and `dnn_ofdm_rx.npz` in the folder of the receiver.

2.  Set 16-QAM and Learned on both. The constellation display of the receiver (Classical) now shows the learned points.

3.  Repeat Part B over the air: lower the TX gain in steps, and at each step record the BER of the four combinations. Always change the constellation at both ends together.

### Part D: Fine-tune the autoencoder’s receiver

1.  With 16-QAM, Learned, PRBS and no coding, tick **Record frames for over-the-air DNN training** for a few minutes, changing the gain and moving the antennas.

2.  Fine-tune the receiver on your recordings, then set `ae_model` to `ae_ofdm_ota.npz` and repeat Part C:

```bash
$ python3 finetune_ae_ota.py ota_capture_*.npz
```

## Conclusion

The OFDM link of [Experiment 47](exp47-deep-learning-ofdm-receiver.md) was turned into an autoencoder: its constellation and its DNN receiver were trained together through a differentiable model of the over-the-air channel, and the learned points can be sent and received in YESDR Studio like any other constellation. Started from Gray QAM, the network kept its grid and labelling and spread the outer points; the learned link was never worse than QAM with the same receiver, and its gain was small (0.1–0.7 dB at a BER of 10^−2^, and a lower error floor), because in this OFDM link the shaping gain is limited and channel estimation from one preamble, the power amplifier and the receiver matter more than the shape of the constellation. Most of the benefit of deep learning comes from the receiver; end-to-end learning becomes more valuable when it is allowed to change more of the waveform, for example to remove pilots.
