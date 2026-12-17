# Experiment 46: Modulation Classification with Classical Machine Learning

!!! info "From the book"
    Part XIV, Machine Learning and Deep Learning. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To classify the seven modulations of [Experiment 45](exp45-modulation-classification-with-deep-learning-cnn.md) (16QAM, 64QAM, BPSK, CPFSK, GFSK, GMSK and QPSK) with five classical machine-learning classifiers (decision tree, k-nearest neighbours, naive Bayes, random forest and support vector machine), to compare three kinds of input (hand-made features, the power spectrum and raw I/Q samples), and to run the best classifier live in YESDR Studio, over the air and in simulation.

## What you will learn

-   How classical machine learning differs from deep learning: features designed by an engineer, then a simple classifier, instead of a network that learns its own features

-   Which properties of a signal identify its modulation: the envelope, higher-order moments, spectral lines of powers of the signal, the instantaneous frequency and the bandwidth

-   How decision trees, k-nearest neighbours, naive Bayes, random forests and support vector machines decide, and why scaling the features matters for some of them

-   Why the same classifiers fail on raw I/Q samples, and what this says about the CNN of [Experiment 45](exp45-modulation-classification-with-deep-learning-cnn.md)

-   How to compare classifiers fairly: the same captures, separate training and testing captures, accuracy against SNR, training and prediction time

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and Receiver for the live part; the rest needs no radio. **Software:** YESDR Studio with the flowgraphs `MODCLS_ML_TRAIN.grc`, `MODCLS_ML_PREDICT.grc` and `MODCLS_ML_SIM.grc`, the transmitter `MODCLS_TX.grc` of [Experiment 45](exp45-modulation-classification-with-deep-learning-cnn.md), and the script `ml_modcls.py`; Python with NumPy, scikit-learn and Matplotlib (`python3 -m pip install scikit-learn matplotlib`). TensorFlow is not needed. **Dataset:** the captures of [Experiment 45](exp45-modulation-classification-with-deep-learning-cnn.md) (`training_data` and `testing_data`, made with `MODCLS_COLLECT.grc` or `MODCLS_SIM.grc`); this experiment reuses them as they are.

## The flowgraphs

**Table 46.2: Flowgraphs and files of the experiment**

| **Flowgraph or file**   | **What it does**                                                                                                                                                                                                                                                                |
|:------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `MODCLS_ML_TRAIN.grc`   | ML Trainer block: computes the chosen features of the dataset and trains and tests the five classifiers in the background. Shows the test accuracy of each as numbers and as a bar chart; **Train all five classifiers again** retrains with the features chosen at that moment |
| `MODCLS_ML_PREDICT.grc` | The receiver chain of [Experiment 45](exp45-modulation-classification-with-deep-learning-cnn.md) (Deep Radio<sup>®</sup> Receiver at 1.92 MS/s, Frequency Xlating FIR Filter, Rational Resampler to 200 kS/s) and the ML Predictor: every 0.25 s the features of 4,096 samples go to the chosen classifier. Same displays as MODCLS_PREDICT                          |
| `MODCLS_ML_SIM.grc`     | As MODCLS_SIM of [Experiment 45](exp45-modulation-classification-with-deep-learning-cnn.md) (Modulation Generator, frequency offset, noise, Dataset Collector) with the ML Predictor: no radios                                                                                                                                              |
| `ml_modcls.py`          | The same features and classifiers from the command line: `train`, `compare` (all classifiers on all three inputs), `predict` (one file), `importance` (random-forest feature importance)                                                                                        |
| `modcls_ml_model/`      | Created by training: `model__.pkl` (scaler, classifier and class names), `confusion_*.png`, `report_*.txt` and `results.csv`                                                                                                                                                    |

The flowgraphs, the script and the folders `training_data` and `testing_data` must be in the same folder (the `flowgraphs` folder of [Experiment 45](exp45-modulation-classification-with-deep-learning-cnn.md)). The transmitter is `MODCLS_TX.grc` of [Experiment 45](exp45-modulation-classification-with-deep-learning-cnn.md). Over the air, use only 865–867 MHz at low power, or a cable with a 30–40 dB attenuator.

## Procedure

### Part A: The dataset

1.  Use the dataset of [Experiment 45](exp45-modulation-classification-with-deep-learning-cnn.md) (Method 3). If you have none, record one without radios: run `MODCLS_ML_SIM.grc` (or `MODCLS_SIM.grc`), and for each of the seven modulations set **Record captures** On, moving the SNR between 0 and 20 dB and the frequency offset between −500 and +500 Hz while it records. 100 captures per class (**num_captures**) are enough for this experiment.

2.  Check that `training_data` and `testing_data` each contain one folder per class.

### Part B: Train the five classifiers

1.  Run `MODCLS_ML_TRAIN.grc` with **Features** = Expert. The status line shows each step; when it shows `DONE`, write the five test accuracies in Table 45.3.

2.  Choose **Power spectrum**, press **Train all five classifiers again**, and note the accuracies; then the same with **Raw I/Q** (this one takes longest: the SVM is trained on a random 4,000 of the examples, which takes one or two minutes).

3.  Or do all of it from a terminal, in the same folder:

```bash
$ python3 ml_modcls.py compare
$ python3 ml_modcls.py importance
```

1.  Open `modcls_ml_model/confusion_rf_expert.png`. Which classes are confused?

### Part C: Live classification

1.  In simulation: run `MODCLS_ML_SIM.grc` with Record Off. Choose **Classifier** = Random forest and **Features** = Expert. The true class is the modulation sent, so **correct (%)** is counted by itself. Lower the SNR step by step and note the accuracy of each modulation; repeat with the other classifiers.

2.  Over the air: transmit with `MODCLS_TX.grc` (866 MHz) and run `MODCLS_ML_PREDICT.grc` with the same carrier, gain and Fine tune as for the dataset. Set **Modulation being transmitted** to the true class and compare the classifiers, and compare with the CNN of [Experiment 45](exp45-modulation-classification-with-deep-learning-cnn.md) (`MODCLS_PREDICT.grc`) on the same signal.

**Table 46.3: Your test accuracy (%)**

| **Input**       | **DT** | **KNN** | **NB** | **RF** | **SVM** |
|:----------------|:-------|:--------|:-------|:-------|:--------|
| Expert features |        |         |        |        |         |
| Power spectrum  |        |         |        |        |         |
| Raw I/Q         |        |         |        |        |         |

## Conclusion

Five classical classifiers were trained on the dataset of [Experiment 45](exp45-modulation-classification-with-deep-learning-cnn.md) and run live in YESDR Studio. With 14 expert features (envelope statistics, moments, spectral lines of *x*^2^, *x*^4^ and *x*^8^, instantaneous-frequency statistics and the shape of the spectrum) the SVM, the random forest and KNN reached about 96 % on testing captures, more than the CNN of [Experiment 45](exp45-modulation-classification-with-deep-learning-cnn.md) on the same data, and separated 16QAM from 64QAM far better, with seconds of training on an ordinary computer and no TensorFlow. The same classifiers on the power spectrum stopped near 60 %, and on raw I/Q samples near chance: classical machine learning is only as good as its features, and features that ignore phase, timing, gain and frequency offset are the knowledge that a CNN otherwise has to learn from many examples. The deep network kept one advantage: at SNRs below the training range it degraded more gracefully.
