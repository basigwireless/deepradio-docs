# Experiment 43: Live Fading-Channel Prediction with Machine Learning

!!! info "From the book"
    Part XIV, Machine Learning and Deep Learning. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To predict the received power of a fading channel a few milliseconds ahead with machine learning, live, in a YESDR Studio flowgraph: a linear regression and a random forest are retrained on line from features of the received signal, and compared with each other and with a simple persistence predictor, for different Doppler shifts and prediction horizons.

## What you will learn

-   Why the received power fades, and how the Doppler shift sets how fast it changes (coherence time)

-   How a frame of IQ samples is turned into 13 features, and how a supervised prediction problem is built from them

-   How a linear regression and a random forest are trained, retrained on line and used for live prediction

-   How to judge a predictor fairly: by aligning each prediction with the frame it predicts, and by comparing it with persistence

-   How the prediction horizon and the Doppler shift limit what can be predicted, and which features the random forest relies on

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver (the Deep Radio<sup>®</sup> Source), with antennas or a cable and a 30–40 dB attenuator; Part A needs no radio. **Software:** YESDR Studio, the flowgraphs `CHPRED_RX.grc` and `CHPRED_SIM.grc`, and `FADING_TX.grc` from [Experiment 11](exp11-small-scale-fading-rayleigh-and-rician-channels.md), in the `flowgraphs` folder of the course files. The predictor needs **scikit-learn** in the same Python as YESDR Studio (`python3 -m pip install scikit-learn`).

## The flowgraphs

-   **FADING_TX** ([Experiment 11](exp11-small-scale-fading-rayleigh-and-rician-channels.md), Deep Radio<sup>®</sup> Transmitter) sends a tone at the carrier frequency (866 MHz by default) through the Clarke fading emulator, so the received power fades as in a mobile channel with a chosen maximum Doppler shift *f*~m~ and, for Rician fading, K-factor.

-   **CHPRED_RX** (Deep Radio<sup>®</sup> Source) receives the carrier and predicts its power. It can also follow any real carrier, such as a GSM broadcast carrier.

-   **CHPRED_SIM** needs no radio: the same fading emulator, a **Throttle**, an interpolator to 240 kS/s and a **Noise Source** take the place of the two radios.

### Receiver: CHPRED_RX

**Step 1 – Capture and band selection.** The Deep Radio<sup>®</sup> Receiver is tuned 250 kHz below the carrier, away from its DC spike, and delivers IQ samples at 1.92 MS/s. A **Frequency Xlating FIR Filter** moves the carrier to 0 Hz (plus the Frequency offset correction), keeps ±100 kHz and decimates by 8 to 240 kS/s. An optional **Noise Source** lowers the SNR.

**Step 2 – The Channel Power Predictor.** This Embedded Python block:

-   forms a frame of the last 1,024 samples every 512 new samples and computes its 13 features (Table 43.1) with NumPy. The power spectrum is the average of Hann-windowed 1,024-point periodograms, sorted from −*f*~s~/2 to +*f*~s~/2 before the centroid, spread and occupied bandwidth are computed;

-   keeps the features of the last 8,000 frames (17 s) and builds the training examples of Equation (43.5) from them with the current *W* and *H*;

-   every **Retrain every** seconds, while **Keep retraining** is ticked, sends the latest 4,000 examples to the **model worker**, a separate Python process (`chpred_models/chpred_worker.py`) that fits both models at a lower priority while the old ones keep predicting. The flowgraph never waits for a fit and never imports scikit-learn itself;

-   asks the worker for a prediction from every new frame and outputs it *H* frames later, at the time of the frame it predicts, together with the persistence prediction *P*~k−H~. The mean absolute errors over the last 200 frames (Equations 43.7 and 43.8) are therefore computed between values that belong to the same frame.

The heart of the block is the construction of the examples and the alignment of the predictions:

```python
idx = (ks[:, None] + np.arange(-W + 1, 1)[None, :]) % HIST   # frames k-W+1 ... k
X = F[idx].reshape(len(ks), W * 13)                         # Equation (43.5)
y = P[(ks + H) % HIST]                                      # RSSI H frames later
...
pred[k + H] = worker_prediction(X_k)      # made now, for frame k + H
persist[k + H] = P[k]                     # persistence, Equation (43.8)
```

**Step 3 – Displays.**

-   a **Time Sink** of the actual RSSI and the three predictions over the last 4 s, on a fixed scale of −80 to 0 dB;

-   a **Vector Sink** with the random-forest importance of the 13 features, numbered as in Table 43.1;

-   a **Number Sink** with the three mean absolute errors, the actual horizon in ms, the number of training examples and the number of fits completed;

-   a **Frequency Sink** of the 240 kS/s band, and the **Status** line, a line of text under the controls that says what the block is doing (the same messages are printed in the console).

**Controls**

| **Control**                                | **Options / range**                         | **Meaning**                                             |
|:-------------------------------------------|:--------------------------------------------|:--------------------------------------------------------|
| Carrier frequency (RX)                     | 50 – 1700 MHz (866 MHz)                     | Same as FADING_TX, or the frequency of a real carrier.  |
| RX gain / Frequency offset correction (RX) | 0 – 49.6 dB / ±50 kHz                       | Receive gain; tuning correction between the two radios. |
| Added noise / Noise amplitude              | 0 – 0.05                                    | Noise added to the received signal.                     |
| Emulated channel (SIM)                     | None, Rayleigh, Rician (Rayleigh)           | Fading model, as in FADING_TX.                          |
| Maximum Doppler shift *f*~m~ (SIM)         | 0.5 – 200 Hz (10 Hz)                        | How fast the channel changes (Equation 43.2).           |
| Rician K-factor (SIM)                      | −10 to 20 dB (6 dB)                         | Line-of-sight to scattered power (Equation 43.1).       |
| Prediction horizon                         | 1, 2, 5, 10, 20 frames (5 frames = 10.7 ms) | How far ahead the power is predicted (Equation 43.6).   |
| Input: past frames *W*                     | 4, 8, 16, 32 (16)                           | How many frames of features form one input.             |
| Retrain every                              | 1, 3, 10 s (3 s)                            | Interval between fits.                                  |
| Keep retraining                            | tick box (ticked)                           | Untick to freeze the models and watch them age.         |

**Transmitting legally.** Over the air, keep FADING_TX between 865 and 867 MHz with a low TX VGA gain, or connect the two radios by a cable with a 30–40 dB attenuator, as in [Experiment 11](exp11-small-scale-fading-rayleigh-and-rician-channels.md).

## Procedure

### Part A: Prediction in simulation (CHPRED_SIM)

1.  Open and run `CHPRED_SIM.grc` with the defaults: Rayleigh fading, *f*~m~ = 10 Hz, horizon 5 frames (10.7 ms), *W* = 16. The status line reports each fit; after about 10 s the models are trained on 4,000 examples.

2.  Watch the time plot. The predictions follow the actual RSSI, including the deep fades, with no visible delay, because each one is drawn at the time of the frame it predicts. Record the three MAE values in Table 42.2.

3.  Change the horizon to 1, 2, 10 and 20 frames. Wait for two fits after each change, since the models must be retrained for the new horizon, and record the MAE values. Compare each horizon with the coherence time from Equation (43.3).

4.  Set *f*~m~ to 50 Hz and repeat steps 2 and 3. Then try 2 Hz.

5.  Look at the importance display. Which features does the random forest use most? Why does the RSSI history matter more than, for example, the skewness?

6.  Untick **Keep retraining**, then change *f*~m~ from 10 to 50 Hz. How do the frozen models do on the faster channel? Tick the box again and watch them recover.

7.  Choose *Rician* with K = 10 dB and then *None*. How do the fades, the MAE and the advantage over persistence change?

### Part B: Over the air (FADING_TX and CHPRED_RX)

1.  Run `FADING_TX.grc` on the Deep Radio<sup>®</sup> Transmitter at 866 MHz with *None (steady tone)*, and `CHPRED_RX.grc` on the receiver at the same carrier. Centre the tone on 0 Hz with the Frequency offset correction, and set the RX gain so that the RSSI is between about −30 and −10 dB.

2.  Select Rayleigh fading at *f*~m~ = 10 Hz in FADING_TX and repeat steps 2–4 of Part A. Record the results in Table 42.2.

3.  With *None* in FADING_TX, walk around the room or move objects near the receiving antenna. Is the real channel slower or faster than the emulated one? Which horizon gives the largest advantage over persistence?

### Part C: A real carrier (CHPRED_RX only)

1.  Stop the transmitter and set the Carrier frequency of CHPRED_RX to a strong continuous carrier, such as a GSM-900 broadcast (BCCH) carrier, for example 956.4 MHz.

2.  Let the models train, then move the receiving antenna slowly and steadily. Compare the MAE of the models and of persistence with those of Part B.

**Table 43.2: Mean absolute error of the predictions**

| **Channel**         | **Horizon (ms)** | **Linear regression (dB)** | **Random forest (dB)** | **Persistence (dB)** | **Best** |
|:--------------------|:-----------------|:---------------------------|:-----------------------|:---------------------|:---------|
| Sim, *f*~m~ = 10 Hz | 2.1              |                            |                        |                      |          |
| Sim, *f*~m~ = 10 Hz | 10.7             |                            |                        |                      |          |
| Sim, *f*~m~ = 10 Hz | 42.7             |                            |                        |                      |          |
| Sim, *f*~m~ = 50 Hz | 10.7             |                            |                        |                      |          |
| Over the air, 10 Hz | 10.7             |                            |                        |                      |          |
| Real carrier        |                  |                            |                        |                      |          |

## Conclusion

The received power of a fading channel can be predicted a few milliseconds ahead from features of the recent frames. Built as a supervised problem, with the features of the last *W* frames as input and the power *H* frames later as the target, a linear regression and a random forest retrained on line both learn how a fade develops. Aligning every prediction with the frame it predicts and comparing it with persistence shows what they really gain: both beat persistence at every horizon, by most when the horizon is a sizeable fraction of the coherence time, while far beyond it the models only fall back towards the average power. Running the predictor live in a flowgraph, with the fitting in a separate process, shows the whole cycle of on-line learning on the received signal itself.
