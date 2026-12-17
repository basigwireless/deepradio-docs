# Experiment 50: Blind Recognition of Convolutional Codes

!!! info "From the book"
    Part XIII, Machine Learning and Deep Learning. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To find out, from the received signal alone, which of seven convolutional encoders a QPSK transmitter is using, with the YESDR Studio flowgraphs `CC_TX.grc` and `CC_RX.grc`; to measure the accuracy of a likelihood classifier frame by frame and against the signal-to-noise ratio; to estimate the code rate and constraint length of an unknown encoder by rank analysis; and to compare these with a machine-learning classifier.

## What you will learn

-   Why recognising the channel code of a signal matters: spectrum monitoring, cognitive and adaptive radio, interoperability and signals intelligence.

-   Why a code cannot be seen in single bits, only in the parity relations between them.

-   How to compute the likelihood of a received block for each candidate encoder with the trellis (forward) algorithm, and why choosing the largest is the best possible decision.

-   How the rank of a binary matrix over GF(2) reveals the rate and memory of an unknown encoder.

-   What a neural network can and cannot learn here, and how features built on parity checks help it.

-   How to show live predictions and class probabilities of two classifiers in YESDR Studio.

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver, with antennas or a cable and a 30–40 dB attenuator. **Software:** YESDR Studio with `CC_TX.grc` and `CC_RX.grc`; Python 3 with NumPy, scikit-learn and (for the CNN) TensorFlow, for the scripts `rank_analysis.py` and `ml_encoder_classifier.py`, which use `cc_lib.py`. All are in the `flowgraphs` folder. Experiments [17](exp17-qpsk-link-synchronisation-and-ber-measurement.md) and [20](exp20-forward-error-correction-convolutional-turbo-polar-and-ldpc-codes.md) (QPSK, frames and convolutional codes) and [Experiment 44](exp44-modulation-classification-with-deep-learning-cnn.md) (classification with neural networks) are the background.

## The flowgraphs

`CC_TX.grc` and `CC_RX.grc` use the RF parts of the coded QPSK link of [Experiment 20](exp20-forward-error-correction-convolutional-turbo-polar-and-ldpc-codes.md) (`FEC_TX.grc` and `FEC_RX.grc`, Tables 20.3 and 20.4). Tables 50.2 and 50.3 list what is different.

**Table 50.2: The transmitter (CC_TX.grc)**

| **Block**                                            | **What it does**                                                                                                                                                                                                                                                                  |
|:-----------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Encoder Frame Builder (Embedded Python)              | Cuts the text into frames of 512 bits, scrambles them, encodes them with the chosen encoder (Table 50.1), and puts the access code and the label word in front. With **cycle** on, it changes the encoder every **cycle_frames** frames, going through all seven classes in turn. |
| Encoder (chooser)                                    | Class 0–6, used when cycling is off. Can be changed while the flowgraph runs.                                                                                                                                                                                                     |
| Cycle through all encoders, Frames per encoder       | For recording a labelled dataset with every class (default 16 frames per class).                                                                                                                                                                                                  |
| RRC filter, Multiply Const, Deep Radio<sup>®</sup> Sink, sliders | As in FEC_TX.grc: 80 ksym/s, 108 kHz, carrier, trim and TX VGA gain.                                                                                                                                                                                                              |

**Table 50.3: The receiver (CC_RX.grc)**

| **Block**                                  | **What it does**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|:-------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Source to Costas Loop                      | As in FEC_RX.grc: one phase-locked sample per symbol.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Encoder Classifier (Embedded Python)       | Finds frames with the access code (Equation 20.4), measures *a* and σ^2^, takes the first 512 coded bits as true-scale LLRs (Equation 50.2) and computes Λ(*C*) for all seven encoders with the forward algorithm (Equations 50.3–50.5), several frames at a time. Reads the label word only to count the accuracy and the confusion matrix, which it prints and saves as `confusion_likelihood.csv` when the flowgraph stops. With **record** on, it saves tanh(*L*/2), the true class, *E*~s~/*N*~0~ and the likelihood decision of every frame to `cc_dataset.npz` (up to 20 000 frames). If `cc_nn_weights.npz` (saved by `ml_encoder_classifier.py`) is in the folder, it also runs the parity-spectrum network on every frame (live prediction); it checks the file every 5 s, so a newly trained network is used without restarting. |
| Number Sink                                | Likelihood decision of the latest frame, decision over the last *N* frames, true class, accuracy since Reset, *E*~s~/*N*~0~, and the decision and accuracy of the network (−1 when there is no network).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Vector Sink (live prediction)              | The probability of each of the seven classes for the latest frame: the posterior of the likelihood classifier (Λ(*C*) turned into probabilities, Figure 50.2a) and the output of the network, side by side.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Time Sink (live prediction)                | The true class, the likelihood decision and the network decision over the last 10 s (Figure 50.2b).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Status line                                | The same, with class names.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Record (chooser), Frames combined (slider) | Recording on or off; *N* of Equation (50.5), default 8.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

## Setting up and running

### Files and software

Copy the files of Table 50.4 from the `flowgraphs` folder. The scripts must be in the same folder as `CC_RX.grc`, because the receiver reads and writes its files there. One computer can run both flowgraphs if both radios are connected to it.

**Table 50.4: Files of the experiment**

| **File**                                                                    | **Computer** | **Purpose**                                                                                           |
|:----------------------------------------------------------------------------|:-------------|:------------------------------------------------------------------------------------------------------|
| `CC_TX.grc`, `tx_message.txt`                                               | Transmitter  | Coded QPSK transmitter and the text it sends                                                          |
| `CC_RX.grc`                                                                 | Receiver     | Receiver, likelihood classifier, recording and live prediction                                        |
| `cc_lib.py`                                                                 | Receiver     | The seven encoders and the likelihood classifier, used by the scripts                                 |
| `rank_analysis.py`                                                          | Receiver     | Blind estimation by rank analysis (Part D)                                                            |
| `ml_encoder_classifier.py`                                                  | Receiver     | Training and testing of the networks (Part E); saves `cc_nn_weights.npz` for live prediction (Part F) |
| **Created while the experiment runs**                                       |              |                                                                                                       |
| `cc_dataset.npz`                                                            | Receiver     | Recorded soft values with labels (Record On)                                                          |
| `confusion_likelihood.csv`, `confusion_network.csv`                         | Receiver     | Confusion matrices, saved when the receiver stops                                                     |
| `cc_nn_weights.npz`, `ml_encoder_accuracy.png`, `rank_analysis_`*`n`*`.png` | Receiver     | Trained network, accuracy plot, rank plots                                                            |

The flowgraphs need only YESDR Studio (GNU Radio 3.10 with NumPy). The scripts need scikit-learn and Matplotlib; TensorFlow is needed only for the optional CNN of Part E:

```bash
$ pip3 install scikit-learn matplotlib
```

Over the air, use only the licence-exempt 865–867 MHz band at low power, or connect the two radios with a cable and a 30–40 dB attenuator.

### The run in brief

1.  **Transmitter.** Open `CC_TX.grc` and run it (F6): carrier 866 MHz, TX VGA gain about 30 dB, **Encoder** 3 (K7 1/2), cycling Off.

2.  **Receiver.** Open `CC_RX.grc` and run it at 866 MHz. Set **rf_gain** so that the 108 kHz signal is 20–30 dB above the noise floor, and wait for four steady clusters in the constellation (move **fine_tune** in 100 Hz steps if they spin). The status line then shows, for example, `True: K7 1/2 | likelihood: K7 1/2 (100.0 % correct of 150 frames) | ... | Es/N0 12.3 dB`.

3.  **Classify** (Parts A and B). Change the encoder at the transmitter, or turn **Cycle through all encoders** On, and lower the TX VGA gain step by step, pressing Reset at each step.

4.  **Record** (Part C). With cycling On, set **Record** On at the receiver for 2–3 minutes; `cc_dataset.npz` grows every 5 s.

5.  **Analyse** (Parts D and E), in a terminal in the folder of the receiver: `python3 rank_analysis.py - -data cc_dataset.npz - -cls 3` and `python3 ml_encoder_classifier.py - -data cc_dataset.npz - -method wht`. Without a recording, add `- -simulate` instead of `- -data …`.

6.  **Live prediction** (Part F). As soon as `cc_nn_weights.npz` is in the folder of the receiver, the running receiver loads it (`network loaded`) and shows both classifiers on the Live prediction displays.

Parts A to F below give each step in detail, with the tables to fill in.

### Troubleshooting

**Table 50.5: Troubleshooting**

| **Symptom**                          | **What to check**                                                                                                  |
|:-------------------------------------|:-------------------------------------------------------------------------------------------------------------------|
| No status line, no frames            | Carrier frequency at both ends, rf_gain, fine_tune; the constellation must show four steady clusters.              |
| “frames skipped (computer too slow)” | The classifier needs about half of one processor core; close other programs.                                       |
| Network decision stays at −1         | `cc_nn_weights.npz` is not in the folder of `CC_RX.grc`; train a network (Part E or F).                            |
| Rank analysis finds no deficiency    | The bits are not reliable enough: record at a higher SNR (8–10 dB or more).                                        |
| `ModuleNotFoundError` in a script    | Install scikit-learn (and TensorFlow for `- -method cnn`); run the script in the folder that contains `cc_lib.py`. |

## Procedure

### Part A: A known encoder

1.  Run `CC_TX.grc` with **Encoder** set to class 3 (K7 1/2) and cycling off, at 866 MHz with a strong signal. Run `CC_RX.grc` and lock it as in [Experiment 20](exp20-forward-error-correction-convolutional-turbo-polar-and-ldpc-codes.md).

2.  The status line shows the true class and the decisions; the accuracy should be 100 % and the *E*~s~/*N*~0~ estimate high.

3.  Change the encoder at the transmitter through all seven classes. Note how quickly the decision follows (one frame), and how long the decision over 8 frames lags.

### Part B: Accuracy against signal level

1.  Turn cycling on (16 frames per encoder), so that all classes are sent in turn.

2.  Lower the TX VGA gain until the *E*~s~/*N*~0~ estimate is about 6 dB. Press Reset, wait 30 s, and record the accuracy in Table 49.6. Repeat at about 4, 2, 0 and −2 dB.

3.  At each level, also note how often the decision over 8 frames is right, by watching it against the true class (or set Frames combined to 1 and to 8 and compare the accuracies).

4.  Stop the receiver at 0 dB and open `confusion_likelihood.csv`. Which classes are confused, and why (Table 50.1, Equation 50.1)?

**Table 50.6: Likelihood classifier accuracy**

| **tx_vga (dB)** | ***E*~s~/*N*~0~ (dB)** | **Accuracy, 1 frame (%)** | **Accuracy, 8 frames (%)** | **Most confused pair** |
|:----------------|:-----------------------|:--------------------------|:---------------------------|:-----------------------|
|                 | 6                      |                           |                            |                        |
|                 | 4                      |                           |                            |                        |
|                 | 2                      |                           |                            |                        |
|                 | 0                      |                           |                            |                        |
|                 | −2                     |                           |                            |                        |

### Part C: Record a dataset

1.  With cycling on, set the gain for an *E*~s~/*N*~0~ of about 8–10 dB, set **Record** to On and let it run for a few minutes (about 150 frames per second are recorded). The status line counts the recorded frames; the file `cc_dataset.npz` is saved every 5 s in the folder of the flowgraph.

2.  For the machine-learning part, record a second dataset at lower gains (for example 2–6 dB), or keep recording while you lower the gain slowly, so that the data covers a range of SNR.

### Part D: Blind estimation of the encoder by rank analysis

1.  In a terminal, in the folder of the flowgraph, run the rank analysis for each class of the high-SNR dataset, for example class 3:

```bash
$ python3 rank_analysis.py --data cc_dataset.npz --cls 3
```

1.  The script prints the rank deficiency for every row length and its estimate of *n*, *k* and *K*, and saves a bar plot. Record the estimates in Table 50.7 and compare them with Table 49.1. (Without a recording, add `- -simulate - -esn0 10` to analyse simulated frames.)

2.  Repeat with a dataset recorded at a lower SNR. At what SNR does the method fail, and why?

**Table 50.7: Rank analysis**

| **Class** | **Deficient row lengths** | ***n*** | **Rate *k*/*n*** | ***K*** |
|:----------|:--------------------------|:--------|:-----------------|:--------|
| 0         |                           |         |                  |         |
| 1         |                           |         |                  |         |
| 2         |                           |         |                  |         |
| 3         |                           |         |                  |         |
| 4         |                           |         |                  |         |
| 5         |                           |         |                  |         |
| 6         |                           |         |                  |         |

### Part E: Machine learning

1.  Train and test the parity-spectrum network on your recording (three quarters for training, one quarter for testing):

```bash
$ python3 ml_encoder_classifier.py --data cc_dataset.npz --method wht
```

1.  The script prints the accuracy of the network and of the likelihood classifier (from the recording) for each band of *E*~s~/*N*~0~, and the confusion matrix of the network, and saves `ml_encoder_accuracy.png`. Which classes does the network confuse? Compare with the span of their parity checks.

2.  Train the 1D CNN on the raw soft values (this takes several minutes per epoch on a laptop):

```bash
$ python3 ml_encoder_classifier.py --data cc_dataset.npz --method cnn --epochs 10
```

1.  Compare its accuracy with guessing (14 %), with the parity-spectrum network and with the likelihood classifier. Explain the difference with [Experiment 44](exp44-modulation-classification-with-deep-learning-cnn.md).

### Part F: Live prediction

1.  Copy `cc_nn_weights.npz`, saved by the script in Part E, to the folder of `CC_RX.grc` (or run the script in that folder). If you have no recording, train a network on simulated frames instead (about a minute):

```bash
$ python3 ml_encoder_classifier.py --simulate --method wht
```

1.  With both flowgraphs running, the receiver loads the network within 5 s and prints `network loaded`. The status line and the Number Sink now show the network’s decision next to the likelihood decision.

2.  Turn cycling on at the transmitter. Watch the **Live prediction** displays (Figure 50.2): the bars show how sure each classifier is about the latest frame, and the time plot shows the decisions following the true class as the transmitter changes encoder.

3.  Lower the TX VGA gain step by step. Note at which *E*~s~/*N*~0~ the likelihood bars stop being a single bar at 1, and how the network’s bars and decisions compare. Which classifier would you trust in a real receiver?

4.  Retrain the network (for example with more data, or a recording at the current SNR) while the flowgraphs run; the receiver picks up the new network by itself. Does live accuracy improve?

![What the live prediction displays show (simulated cycling run at ](images/exp50-fig1.webp)

*Figure 50.2: What the live prediction displays show (simulated cycling run at *E*~s~/*N*~0~ = 3 dB). (a) Probability of each class for one frame sent with the K7 2/3 encoder: the likelihood classifier is certain and right, the network spreads its probability. (b) Decisions frame by frame against time as the transmitter cycles through the encoders (16 frames each, about 0.1 s): likelihood 99 % correct, network 41 %.*

## Conclusion

A convolutional encoder leaves no trace in the statistics of single coded bits, only in parity relations between them. Given a list of candidates, the likelihood of the received soft values under each encoder, computed with the trellis forward algorithm, identifies the encoder from a single frame of 512 bits at an *E*~s~/*N*~0~ of a few dB, and combining frames extends this to 0 dB and below. Without a list, the rank of binary matrices over GF(2) reveals the period, rate and memory of the encoder at high SNR. Generic neural networks struggle with this task unless they are given features built on parity checks, which shows how much the right representation matters in machine learning.
