# Experiment 49: Human Activity Recognition from OFDM CSI

!!! info "From the book"
    Part XIII, Machine Learning and Deep Learning. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To use the OFDM link of Experiments [47](exp47-deep-learning-ofdm-receiver.md) and [48](exp48-end-to-end-learned-ofdm-autoencoder-constellations.md) as a sensor: to extract the channel state information (CSI) from every received frame, to record how it changes while a person is absent, still, walking or waving in the room, and to recognise these four activities with a 1-D convolutional neural network and with a random forest on hand-made features, live in YESDR Studio.

## What you will learn

-   What channel state information is, and how a receiver measures it from the preamble of every OFDM frame

-   How a person changes the radio channel: an extra path that moves, the Doppler effect, shadowing of the direct path

-   Why a 1.5 MHz wide link at 866 MHz sees the person mainly as a change of level over time, not as a change across the subcarriers

-   How to turn a stream of CSI into a dataset of labelled 5-second examples, and how to train a CNN on it

-   Why the static multipath of a room must be removed before classification, so that a model trained in one room works in another

**Hardware:** the Deep Radio<sup>®</sup> Transmitter (HackRF or LimeSDR) and Receiver (RTL-SDR) with antennas, placed 2–4 m apart in a room, or nothing for the simulation. **Software:** YESDR Studio with the transmitter `AE_OFDM_TX.grc` of [Experiment 48](exp48-end-to-end-learned-ofdm-autoencoder-constellations.md) (or `OFDM_TX_coded_v4.grc`) in **Continuous** mode, the flowgraphs `SENSE_RX.grc`, `SENSE_TRAIN.grc` and `SENSE_SIM.grc`, and the script `sensing.py`. Live prediction needs NumPy and scikit-learn; training the CNN needs TensorFlow (as in [Experiment 44](exp44-modulation-classification-with-deep-learning-cnn.md)). Over the air, use only 865–867 MHz at low power.

## The flowgraphs

**Table 49.1: Flowgraphs and files of the experiment**

| **Flowgraph or file** | **What it does**                                                                                                                                                                                                                                                                                                                                                                   |
|:----------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `SENSE_RX.grc`        | RTL-SDR at 1.92 MS/s, DC blocker, coarse frequency correction and Rational Resampler ×25/24 (2 MS/s, as in [Experiment 47](exp47-deep-learning-ofdm-receiver.md)); CSI Extractor; raster of the CSI change of the 48 subcarriers, CSI level over 20 s, frames received per 20 ms and a motion indicator; CSI Recorder (choose the **Activity**, switch **Record** on); Sensing Predictor with the CNN or the random forest |
| `SENSE_SIM.grc`       | The same without radios: OFDM Sounder (the transmitter in Continuous mode), Room Channel (three rooms, four activities, paths summed into a FIR filter every 1 ms) and noise                                                                                                                                                                                                       |
| `SENSE_TRAIN.grc`     | Sensing Trainer: trains the CNN (TensorFlow) and the random forest in the background, with the accuracy per epoch and the test accuracy of both                                                                                                                                                                                                                                    |
| `sensing.py`          | `simulate` (dataset of a simulated room), `train`, `test`, `predict`                                                                                                                                                                                                                                                                                                               |
| `sensing_model/`      | `sensing_cnn.npz`, `sensing_rf.pkl` (trained on simulated room 1; replace them by training on your recordings), confusion matrices, `results.csv`                                                                                                                                                                                                                                  |

## Procedure

### Part A: Look at the CSI (simulation)

1.  Run `SENSE_SIM.grc`. **Frames received per 20 ms** should be 20. Watch the raster and the CSI level for each **Activity**. Do the 48 subcarriers change together or separately? How large is the motion indicator for each activity?

2.  Lower the SNR to 5 dB. Which activities can you still tell apart by eye?

### Part B: Record a dataset over the air

1.  Run `AE_OFDM_TX.grc` with **Transmit mode** = Continuous at 866 MHz, low gain, and `SENSE_RX.grc` with the coarse frequency correction of [Experiment 47](exp47-deep-learning-ofdm-receiver.md). Set a fixed **RX gain** so that the CSI level is stable when nobody moves and **frames received** is 20.

2.  For each activity in turn (empty room; a person sitting still 1–2 m from the antennas; walking around the room; standing and waving a hand), choose the **Activity**, switch **Record** on and perform the activity until the status line shows 100 captures (about 9 minutes per activity). Keep the antennas and furniture where they are.

3.  Record a second, smaller set on another day or with the antennas in another place, for Part D.

### Part C: Train and classify live

1.  Run `SENSE_TRAIN.grc` (or `python3 sensing.py train`) in the same folder. Note the test accuracy of both models in Table 48.2.

2.  Run `SENSE_RX.grc` again with Record off and **Score** = Yes. Perform each activity and note the accuracy of the CNN and of the random forest.

### Part D: A new room

1.  Test the models on the second recording: `python3 sensing.py test --testing-dir <folder>`. Which activities suffer?

2.  In simulation: `python3 sensing.py simulate --room 1`, `python3 sensing.py train`, then `python3 sensing.py simulate --room 2 --captures 0 --testing-dir testing_room2` and `python3 sensing.py test --testing-dir testing_room2`.

**Table 49.2: Your accuracy (%)**

| **Test**                              | **CNN** | **Random forest** |
|:--------------------------------------|:--------|:------------------|
| Testing captures, same room           |         |                   |
| Live, same room                       |         |                   |
| Second recording (other day or place) |         |                   |

## Conclusion

The OFDM link measures its own channel 1,000 times a second, and the same measurement that equalises the data can tell whether a room is empty and what a person in it is doing. At 866 MHz and 1.5 MHz bandwidth the person mainly changes the level of all subcarriers together, by tenths of a dB when breathing and by several dB when walking. After the fixed pattern of the room is removed, a 1-D CNN and a random forest on ten hand-made features recognised four activities in simulation with 87–96 % accuracy, also in rooms they were not trained in. Wireless sensing reuses the communication signal and needs no camera. That is also why it raises privacy questions: a link can tell whether someone is at home.
