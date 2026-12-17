# Experiment 56: Deep Joint Source–Channel Coding (Deep JSCC)

!!! info "From the book"
    Part XIV, Semantic Communications. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To send images with a learned encoder and decoder (deep joint source-channel coding, Deep JSCC). Each 8 × 8 colour patch becomes 24 complex symbols placed directly on the subcarriers, with no bits and no metadata. The experiment compares Deep JSCC with SoftCast at the same number of channel symbols and with digital transmission.

## What you will learn

-   How an autoencoder with a noisy channel in the middle learns a joint source and channel code

-   Why power normalisation and training at many SNRs matter

-   How the receiver combines MMSE shrinking of the symbols with the learned decoder

-   Where Deep JSCC beats SoftCast and digital transmission, and where it does not

**Hardware:** as in [Experiment 55](exp55-softcast-image-transmission-graceful-degradation-with-snr.md). **Software:** YESDR Studio with `SEM2_DeepJSCC_TX.grc`, `SEM2_DeepJSCC_RX.grc` and the model `sem2_deepjscc_model.npz` in the same folder; for retraining, `sem2_train_deepjscc.py` with `semnn.py` (NumPy only, no GPU). Experiments [48](exp48-end-to-end-learned-ofdm-autoencoder-constellations.md) and [55](exp55-softcast-image-transmission-graceful-degradation-with-snr.md) first.

## The flowgraphs

**Table 56.1: Flowgraphs and files**

| **Flowgraph or file**                | **What it does**                                                                                                                                                                                                                                      |
|:-------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `SEM2_DeepJSCC_TX.grc`               | Deep JSCC Image Sender (NumPy encoder); modes: Deep JSCC only; then SoftCast at the same bandwidth (25 %); then digital; all three                                                                                                                    |
| `SEM2_DeepJSCC_RX.grc`               | Deep JSCC Image Receiver: collects each patch’s symbols, MMSE, decoder; SoftCast and digital as in [Experiment 55](exp55-softcast-image-transmission-graceful-degradation-with-snr.md); three Image Viewers                                                                                                                 |
| `sem2_deepjscc_model.npz`            | Trained encoder and decoder (*K* = 24)                                                                                                                                                                                                                |
| `sem2_train_deepjscc.py`, `semnn.py` | Retraining: `python3 sem2_train_deepjscc.py [images or folders] [--steps 30000] [--k 24]`. With no images it uses the two photos bundled with scikit-learn; about 20 min on 2 CPU cores for 24,000 steps. The flowgraphs read *K* from the model file |

## Procedure

1.  Run both flowgraphs in mode **All three** with one of your photos. Type the original file in the receiver’s reference box. Note the packets and the PSNR of each method in the status line.

2.  Raise **Added noise amplitude** step by step and compare the three images.

3.  Retrain the model on 10–20 of your own photos, test it on photos it has not seen, and compare the PSNR with the supplied model.

4.  Retrain with `--k 12` and `--k 48`. How do the packets and the quality change?

## Conclusion

A learned encoder and decoder send an image as a short sequence of analog symbols that need no protection, no metadata and no exact reception, and degrade gracefully down to negative SNRs. Their quality ceiling is set by the size of the network and the training images. The designed SoftCast is better at high SNR, the learned code at low SNR and with losses.
