# Experiment 42: Primary-User Activity Prediction with SVM, CNN and LSTM

!!! info "From the book"
    Part XIV, Machine Learning and Deep Learning. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To detect and predict the ON/OFF activity of a primary user with an energy detector and three machine-learning models, a support vector machine (SVM), a one-dimensional convolutional neural network (CNN) and a long short-term memory (LSTM) network, all trained and run inside YESDR Studio flowgraphs, and to compare their decisions with the energy detector, with the true state of the transmitter and with a simple persistence predictor.

## What you will learn

-   How the energy detector of [Experiment 41](exp41-spectrum-sensing-by-energy-detection.md) labels windows of received samples as ON or OFF, so that training data can be collected without manual labelling

-   How to choose the energy threshold from the histogram of window energies

-   How an SVM, a 1D CNN and an LSTM are trained on the same labelled windows, and what each one sees

-   The difference between *detecting* the present state of a channel and *predicting* its future state

-   Why a periodic activity pattern can be predicted, why a random (memoryless) one cannot, and how the persistence baseline shows the difference

-   How to train, save, reload and run a model inside a running flowgraph

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver (the Deep Radio<sup>®</sup> Source), with antennas or a cable and a 30–40 dB attenuator; Part A needs no radio. **Software:** YESDR Studio and the three flowgraphs `ONOFF_TX.grc`, `ONOFF_RX.grc` and `ONOFF_SIM.grc` in the `flowgraphs` folder of the course files. The learner needs **scikit-learn** (SVM) and **TensorFlow** with Keras (CNN and LSTM) installed in the same Python as YESDR Studio, for example with `python3 -m pip install scikit-learn tensorflow`. If one of them is missing, the flowgraph still runs and the status line says which model cannot be used.

## The flowgraphs

Three flowgraphs are used. All carry the YESDR Studio banner and keep every display on a fixed scale.

-   **ONOFF_TX** (Deep Radio<sup>®</sup> Transmitter) is the primary user. It uses the **Primary User Generator** of [Experiment 41](exp41-spectrum-sensing-by-energy-detection.md) at 2.1667 MS/s, set by default to GSM-like bursts that switch ON and OFF *periodically* with a 20 ms period and a duty cycle of 0.3, 250 kHz above the carrier (866 MHz by default). The activity can also be *Random ON/OFF*, with exponential ON and OFF times of the same mean.

-   **ONOFF_RX** (Deep Radio<sup>®</sup> Source) receives the primary user, learns from it and predicts it.

-   **ONOFF_SIM** needs no radio. The Primary User Generator, a **Throttle** and a **Noise Source** take the place of the two radios, and the generator’s ON/OFF state is fed to the learner as the *true state*, so that the energy detector and every model can be scored against the truth.

### Receiver: ONOFF_RX

**Step 1 – Capture and band selection.** The Deep Radio<sup>®</sup> Receiver delivers IQ samples at 1.92 MS/s. A **Frequency Xlating FIR Filter** shifts the primary user from 250 kHz to 0 Hz (plus the Frequency offset correction), keeps ±100 kHz and decimates by 8, giving 240 kS/s, the rate of Equation (42.2). An optional **Noise Source** lowers the SNR. A **Constant Source** of −1 tells the learner that the true state is unknown.

**Step 2 – The ON/OFF Learner.** This Embedded Python block cuts the samples into windows of *N* = 200 and, for each window, computes *E*~k~ (Equation 42.1) and the energy-detector decision (Equation 42.3). It also:

-   stores the windows while **Record** is ticked, up to 10,000 (8.3 s). The labels are made only when training starts, from the threshold set at that moment, so the threshold can still be moved after recording;

-   trains the selected model when **TRAIN** is pressed. The training runs in a separate Python process, the **model worker** (`onoff_models/onoff_worker.py`, written by the block when the flowgraph starts), at a lower priority, so the radio and the displays keep running. Its progress is printed in the YESDR Studio console and the result appears in the **Status** line;

-   runs the selected model on every new window, also in a model worker, 60 windows (50 ms) at a time so that one model call serves many windows. When the flowgraph starts, or when the model is changed, a model saved earlier is loaded from `onoff_models`.

The flowgraph itself never imports scikit-learn or TensorFlow. A machine-learning library that fails, for example a TensorFlow build that needs a newer CPU (it stops with an *illegal instruction*), a library version conflict or a lack of memory, therefore stops only the model worker: the flowgraph keeps running, and the status line says what happened and how to fix it.

The training step labels the windows and fits the model. For the CNN:

```python
y = (10 * np.log10(E) > thr).astype(np.float32)   # energy-detector labels, Eq. (42.3)
x_ref = np.sqrt(np.median(E))                     # fixed input scale, saved with the model
model = keras.Sequential([keras.Input(shape=(200, 1)),
    layers.Conv1D(32, 5, activation='relu'), layers.MaxPooling1D(2),
    layers.Conv1D(64, 5, activation='relu'), layers.MaxPooling1D(2),
    layers.Conv1D(128, 3, activation='relu'), layers.GlobalAveragePooling1D(),
    layers.Dropout(0.1), layers.Dense(64, activation='relu'),
    layers.Dense(1, activation='sigmoid')])
model.compile(optimizer='adam', loss='binary_crossentropy', metrics=['accuracy'])
model.fit(X / x_ref, y, epochs=epochs, batch_size=64, validation_split=0.2)
```

For the LSTM, each input is 10 consecutive windows and its target is the label *h* windows after the last of them:

```python
idx = np.arange(n)[:, None] + np.arange(10)[None, :]
Xs = X[idx] / x_ref                         # (n, 10, 200): windows k-9 ... k
ys = y[np.arange(n) + 9 + h]                # state of window k + h
model = keras.Sequential([keras.Input(shape=(10, 200)),
                          layers.LSTM(64), layers.Dense(1, activation='sigmoid')])
model.fit(Xs, ys, epochs=epochs, batch_size=32, validation_split=0.2, shuffle=True)
```

Training stops early when the validation loss has not improved for 4 epochs, and the weights of the best epoch are kept, so the **Training epochs** control is an upper limit. Keras takes the validation set from the *end* of the data. For the LSTM this is the last 20 % of the recording in time order, which is the honest test of a predictor; the CNN’s windows are shuffled first. The SVM keeps a stratified random 20 % of the windows. While running, the learner stores each LSTM prediction and outputs it at the time of the window it predicts, so that the model trace lines up with the energy detector.

**Step 3 – Displays.** At 1,200 windows per second the learner drives:

-   a **Time Sink** of *E*~k~ and λ in dB over 1 s, on a fixed scale of −100 to 0 dB;

-   a **Vector Sink** with the histogram of *E*~k~ over the last 2 s in 1 dB bins, with a marker at λ: put λ in the valley between the noise and signal humps;

-   a **Time Sink** of the states over 0.5 s, stacked like a logic analyser: the energy detector at 0 and 1, the model’s decision and its probability of ON between 1.5 and 2.5 and, in ONOFF_SIM only, the true state at 3 and 4;

-   a **Number Sink** with the number of recorded windows, the percentage of them labelled ON, the validation accuracy of the selected model, how often the model agrees with the energy detector over the last second and the persistence accuracy for the chosen horizon (Equation 42.8). ONOFF_SIM adds the accuracy of the model and of the energy detector against the true state;

-   a **Frequency Sink** of the 240 kS/s band, and the **Status** line, a line of text under the controls that says what the block is doing (the same messages are printed in the console).

**Table 42.1: 1D CNN layers**

| **Layer**                           | **Output shape** | **Parameters** |
|:------------------------------------|:-----------------|:---------------|
| Input                               | (200, 1)         | 0              |
| Conv1D, 32 filters of size 5, ReLU  | (196, 32)        | 192            |
| MaxPooling1D (2)                    | (98, 32)         | 0              |
| Conv1D, 64 filters of size 5, ReLU  | (94, 64)         | 10,304         |
| MaxPooling1D (2)                    | (47, 64)         | 0              |
| Conv1D, 128 filters of size 3, ReLU | (45, 128)        | 24,704         |
| GlobalAveragePooling1D              | \(128\)          | 0              |
| Dropout (0.1)                       | \(128\)          | 0              |
| Dense, 64, ReLU                     | \(64\)           | 8,256          |
| Dense, 1, sigmoid                   | \(1\)            | 65             |
| **Total**                           |                  | **43,521**     |

The LSTM layer has 4 × (64 × (200 + 64) + 64) = 67,840 parameters and the output layer 65, giving 67,905 in total.

**Controls of the three flowgraphs**

| **Control**                       | **Options / range**                                              | **Meaning**                                                                        |
|:----------------------------------|:-----------------------------------------------------------------|:-----------------------------------------------------------------------------------|
| Carrier frequency (TX, RX)        | 50 – 1700 MHz (866 MHz)                                          | Carrier of both radios; the primary user is 250 kHz above it.                      |
| Primary user activity (TX, SIM)   | Always ON, Always OFF, Periodic ON/OFF, Random ON/OFF (Periodic) | When the primary user transmits.                                                   |
| Signal type (TX, SIM)             | GSM-like bursts, band-limited noise, single tone                 | What the primary user transmits.                                                   |
| ON+OFF period (TX, SIM)           | 5 – 100 ms (20 ms)                                               | Period of the periodic mode; mean period of the random mode.                       |
| Duty cycle (TX, SIM)              | 0.05 – 0.95 (0.3)                                                | Fraction of the time the primary user is ON.                                       |
| Signal level (TX, SIM)            | −40 or −50 to 0 dB (−10 dB TX, −25 dB SIM)                       | Digital level of the signal.                                                       |
| Channel noise amplitude (SIM)     | 0 – 0.05 (0.01)                                                  | Noise added in the simulation.                                                     |
| TX VGA gain / RX gain             | 0 – 47 dB / 0 – 49.6 dB                                          | Transmit and receive gain.                                                         |
| Frequency offset correction (RX)  | −50 to +50 kHz (0)                                               | Tuning correction between the two radios.                                          |
| Energy threshold λ (RX, SIM)      | −100 to 0 dB (−40 dB)                                            | Threshold of the energy detector and of the training labels.                       |
| Record (RX, SIM)                  | tick box                                                         | Ticking it starts a new recording of up to 10,000 windows.                         |
| Model (RX, SIM)                   | SVM, 1D CNN, LSTM                                                | Model to train and to run.                                                         |
| LSTM prediction horizon (RX, SIM) | 1, 6, 12, 24 windows (6)                                         | How far ahead the LSTM predicts (0.83 – 20 ms).                                    |
| Training epochs (RX, SIM)         | 5, 10, 20, 50 (20)                                               | Most passes through the data for the CNN and the LSTM (training may stop earlier). |
| TRAIN (RX, SIM)                   | push button                                                      | Trains the selected model on the recorded windows.                                 |

**Transmitting legally.** As in [Experiment 41](exp41-spectrum-sensing-by-energy-detection.md), the GSM-like signal lies 125–375 kHz above the carrier, so over the air keep the transmitter’s Carrier frequency between 865.0 and 866.6 MHz, in the licence-exempt band, with a low transmit gain; otherwise connect the two radios by a cable with a 30–40 dB attenuator. Never transmit a GSM-like signal over the air in a GSM or other licensed band. The receiver may be tuned anywhere.

## Procedure

### Part A: Learning in simulation (ONOFF_SIM)

1.  Open and run `ONOFF_SIM.grc`. Leave every control at its default: GSM-like bursts, periodic activity, 20 ms period, duty cycle 0.3.

2.  **Choose the threshold.** Look at the histogram. It has two humps: the noise windows near −50 dB and the signal windows near −31 dB. Set the **Energy threshold λ** in the valley between them (the default −40 dB is there). Check that the energy detector trace follows the true state.

3.  **Record.** Tick **Record** and wait until the Number Sink shows 10,000 recorded windows (about 8 s) and the status line says the recording is complete. Untick Record. Note the percentage labelled ON; compare it with the duty cycle.

4.  **SVM and CNN.** Select **SVM** and press **TRAIN**. When the status line reports the validation accuracy, read the agreement with the energy detector and the accuracy against the true state. Repeat with the **1D CNN**. Record the values in Table 41.2.

5.  **LSTM.** Select **LSTM** with a horizon of 6 windows (5 ms) and press TRAIN. Compare its accuracy with the persistence baseline in the Number Sink and with Equation (42.8). On the states display, the model trace should switch at the same moments as the true state, although it decides 5 ms in advance.

6.  Repeat the LSTM training with horizons of 1, 12 and 24 windows. Each horizon needs its own training. What is the persistence accuracy at 24 windows (one full period), and why?

7.  **Random activity.** Set the activity to *Random ON/OFF*, record again and retrain the LSTM with a horizon of 6. Compare its accuracy with the persistence baseline now. Then try the SVM trained on the periodic recording on the random signal: does a detector care about the activity pattern?

8.  **Noise.** Return to periodic activity and raise the **Channel noise amplitude** until the two humps of the histogram start to merge. Note how the accuracy of the energy detector and of the saved models against the true state changes.

### Part B: Over the air (ONOFF_TX and ONOFF_RX)

1.  Open `ONOFF_TX.grc` on the Deep Radio<sup>®</sup> Transmitter and `ONOFF_RX.grc` on the receiver, both at 866 MHz. Set the activity to *Always ON* and centre the signal on 0 Hz in the receiver’s Frequency Sink with the Frequency offset correction, as in [Experiment 41](exp41-spectrum-sensing-by-energy-detection.md).

2.  Set the activity to *Periodic ON/OFF*. Adjust the RX gain so that the two humps of the histogram are well apart, then set λ in the valley.

3.  Record 10,000 windows and train the three models in turn, as in Part A. There is no true state over the air, so compare each model with the energy detector and the LSTM with the persistence baseline. Fill in Table 41.2.

4.  Stop and restart `ONOFF_RX.grc`. The status line reports that the saved models are loaded; select each in turn and check that it still works without retraining.

5.  Change the RX gain by 10 dB without retraining. What happens to the energy-detector decisions and to each model? Explain with the scaling described in the theory.

### Part C: A real GSM carrier (ONOFF_RX only)

1.  Stop the transmitter. Set the receiver’s Carrier frequency 0.25 MHz below a GSM-900 downlink carrier, for example 956.75 MHz to sense 957 MHz, and find a carrier whose activity varies (its histogram has two humps).

2.  Record, choose λ and train the SVM, the CNN and the LSTM with horizons of 1 and 6 windows. Is the activity of the real carrier more like the periodic or the random primary user?

**Table 42.2: Accuracy of the models (horizon 6 windows for the LSTM)**

| **Signal**   | **Model** | **Validation (%)** | **Agrees with detector (%)** | **Against true state (%)** | **Persistence (%)** |
|:-------------|:----------|:-------------------|:-----------------------------|:---------------------------|:--------------------|
| Periodic     | SVM       |                    |                              |                            |                     |
| Periodic     | 1D CNN    |                    |                              |                            |                     |
| Periodic     | LSTM      |                    |                              |                            |                     |
| Random       | LSTM      |                    |                              |                            |                     |
| Over the air | SVM       |                    |                              | –                          |                     |
| Over the air | LSTM      |                    |                              | –                          |                     |

## Conclusion

An energy detector with a well-placed threshold labels received windows as ON or OFF, and these labels are enough to train machine-learning models without any manual work. The SVM and the 1D CNN learn to *detect* the present state, and do so as well as the detector that labelled them, but no better: they inherit its threshold and its errors at the edges of the bursts. The LSTM learns to *predict* the state several milliseconds ahead, and beats the persistence baseline by a wide margin when the activity has a pattern, but not when the ON and OFF times are random and memoryless. Training, saving and running the models inside the flowgraph shows the whole cycle, from data collection to live prediction, on the signal itself.
