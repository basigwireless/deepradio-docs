# Experiment 46: Modulation Classification from Spectra of Signal Powers

!!! info "From the book"
    Part XIV, Machine Learning and Deep Learning. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To classify modulations from FFT (Welch power spectrum) features with five classical classifiers, to show why the spectrum of the received signal alone cannot tell BPSK, QPSK, 16QAM and 64QAM apart, and to remove this limit with the spectra of the squared and fourth-power signal (*x*^2^ and *x*^4^), first with BPSK, QPSK and GMSK and then with all seven modulations of [Experiment 44](exp44-modulation-classification-with-deep-learning-cnn.md).

## What you will learn

-   How the Welch method estimates a power spectrum from many FFTs, and how to turn it into a feature vector that does not depend on the receiver gain

-   Why linear modulations with the same pulse and symbol rate have the same spectrum, whatever their constellation

-   How squaring a BPSK signal and raising a QPSK signal to the fourth power removes the modulation and creates a spectral line, and what the lines of FSK signals look like

-   How to watch these lines live in YESDR Studio with two Multiply blocks and a Frequency Sink

-   Why training and prediction must compute the features in exactly the same way

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and Receiver for the live part; the rest needs no radio. **Software:** YESDR Studio with the flowgraphs `MODCLS_FFT_TRAIN.grc`, `MODCLS_FFT_PREDICT.grc` and `MODCLS_FFT_SIM.grc`, the transmitter `MODCLS_TX.grc` of [Experiment 44](exp44-modulation-classification-with-deep-learning-cnn.md), and the script `fft_modcls.py`; Python with NumPy, scikit-learn and Matplotlib. **Dataset:** the captures of [Experiment 44](exp44-modulation-classification-with-deep-learning-cnn.md) (`training_data` and `testing_data`), as for [Experiment 45](exp45-modulation-classification-with-classical-machine-learning.md).

## The flowgraphs

**Table 46.2: Flowgraphs and files of the experiment**

| **Flowgraph or file**    | **What it does**                                                                                                                                                                                                                                                                                                                                               |
|:-------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `MODCLS_FFT_TRAIN.grc`   | FFT Trainer block: computes the chosen input (**Spectrum of x** or **Spectra of x, x^2^ and x^4^**) for every capture and trains and tests the five classifiers in the background, on all class folders or only BPSK, QPSK and GMSK (**Classes**). Test accuracies as numbers and bars; **Train all five classifiers again** retrains with the current choices |
| `MODCLS_FFT_PREDICT.grc` | Receiver chain of [Experiment 44](exp44-modulation-classification-with-deep-learning-cnn.md) (Deep Radio<sup>®</sup> Receiver 1.92 MS/s, Xlating FIR ÷8, Rational Resampler ×5/6: 200 kS/s); an AGC and two Multiply blocks make *x*^2^ and *x*^4^, shown together in one Frequency Sink; the FFT Predictor classifies 16,384 samples every 0.25 s with the chosen model                                                                            |
| `MODCLS_FFT_SIM.grc`     | The same without radios: Modulation Generator, frequency offset and noise, the Dataset Collector, the spectra of *x*, *x*^2^, *x*^4^ and the FFT Predictor                                                                                                                                                                                                     |
| `fft_modcls.py`          | The same features and classifiers from the command line: `train`, `compare`, `predict`, `spectra` (average spectra of each class, `spectra.png`); `--classes` selects class folders                                                                                                                                                                            |
| `modcls_fft_model/`      | Created by training: `model__.pkl`, `confusion_*.png`, `report_*.txt`, `results.csv`                                                                                                                                                                                                                                                                           |

Keep the flowgraphs, the script and the dataset folders in the same folder. The transmitter is `MODCLS_TX.grc` of [Experiment 44](exp44-modulation-classification-with-deep-learning-cnn.md). Over the air, use only 865–867 MHz at low power, or a cable with a 30–40 dB attenuator.

## Procedure

### Part A: Look at the spectra

1.  Run `MODCLS_FFT_SIM.grc` (no radios). Set the SNR to 20 dB and the frequency offset to 300 Hz.

2.  Choose BPSK, QPSK, 16QAM and 64QAM in turn and look at the upper spectrum display (spectrum of *x*): does it change? Then look at the display of *x*, *x*^2^ and *x*^4^. Where are the lines for BPSK, for QPSK, for 16QAM? Change the frequency offset: how far does each line move?

3.  Choose CPFSK, GFSK and GMSK: where are their lines in *x*^2^?

4.  Lower the SNR until the lines disappear into the pedestal. Note the SNR.

### Part B: Train with the spectrum alone, then with the spectra of the powers

1.  Run `MODCLS_FFT_TRAIN.grc` with **Input** = Spectrum of x and **Classes** = BPSK, QPSK and GMSK only. Note the five accuracies in Table 45.3.

2.  Choose **Spectra of x, x^2^ and x^4^** and press **Train all five classifiers again**. Then repeat both with **Classes** = All class folders.

3.  Or from a terminal, in the same folder:

```bash
$ python3 fft_modcls.py compare --classes BPSK QPSK GMSK
$ python3 fft_modcls.py compare
$ python3 fft_modcls.py spectra
```

1.  Open `modcls_fft_model/confusion_svm_psd.png`. Which classes are confused, and why?

### Part C: Live classification

1.  In `MODCLS_FFT_SIM.grc`, with Record Off, choose **Classifier** = Support vector machine and **Input** = Spectra of x, x^2^ and x^4^. Change the modulation and the SNR and watch the probabilities; then switch the input to Spectrum of x (the models of both inputs must have been trained with all class folders).

2.  Over the air: transmit with `MODCLS_TX.grc` at 866 MHz and run `MODCLS_FFT_PREDICT.grc` with the carrier, gain and Fine tune of your dataset. Set **Modulation being transmitted** and compare the classifiers. Watch the lines of the received signal in the display of *x*, *x*^2^ and *x*^4^: their positions tell you the remaining carrier offset (2Δ*f* or 4Δ*f*).

**Table 46.3: Your test accuracy (%)**

| **Classes, input** | **DT** | **KNN** | **NB** | **RF** | **SVM** |
|:-------------------|:-------|:--------|:-------|:-------|:--------|
| 3, spectrum of x   |        |         |        |        |         |
| 3, x, x^2^, x^4^   |        |         |        |        |         |
| 7, spectrum of x   |        |         |        |        |         |
| 7, x, x^2^, x^4^   |        |         |        |        |         |

## Conclusion

The Welch power spectrum is an easy and robust feature, and it recognises the FSK signals at any SNR, but it cannot separate linear modulations that share a pulse and a symbol rate: with BPSK, QPSK and GMSK every classifier stopped at the two thirds predicted by Equation (46.2). The spectra of *x*^2^ and *x*^4^ add what is missing, a line where the power of the signal removes its modulation, and raised the accuracy to 100 % for the three classes and to 95 % for all seven with an SVM, with FFTs as the only signal processing. The same lines can be seen live in YESDR Studio with two Multiply blocks, and they also measure the carrier offset.
