# Experiment 57: Task-Oriented Communication: Digit Recognition

!!! info "From the book"
    Part XIV, Semantic Communications. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To send handwritten digits to a receiver whose task is to recognise them, not to display them. A learned encoder turns each digit into only 4 complex symbols, and the receiver’s classifier decides the digit straight from the noisy symbols. The experiment compares this with sending the pixels digitally and classifying the received picture.

## What you will learn

-   What task-oriented (goal-oriented) communication is: the receiver needs a decision, not a copy

-   How an encoder and a classifier are trained together through a noisy, lossy channel

-   Why 4 symbols can be enough when the receiver only needs 1 of 10 answers

-   How to compare a semantic and a digital link fairly: correct decisions per channel symbol

**Hardware:** as in [Experiment 55](exp55-softcast-image-transmission-graceful-degradation-with-snr.md). **Software:** YESDR Studio with `SEM3_TaskOriented_TX.grc`, `SEM3_TaskOriented_RX.grc` and `sem3_task_model.npz`; for retraining `sem3_train_task.py` with `semnn.py` (about 10 s).

## The flowgraphs

**Table 57.1: Flowgraphs**

| **Flowgraph**              | **What it does**                                                                                                                                                                              |
|:---------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `SEM3_TaskOriented_TX.grc` | Task-Oriented Semantic Sender: a batch of 50, 100, 250 or 500 test digits, semantic (4 symbols per digit), digital (pixels + CRC) or both; an Image Viewer shows the batch                    |
| `SEM3_TaskOriented_RX.grc` | Task-Oriented Semantic Receiver: MMSE on each digit’s symbols, classifier; two grids of answers (green right, red wrong, gray lost to the CRC); packet counts and accuracy in the status line |

## Procedure

1.  Run both flowgraphs in mode **Semantic, then digital** with 100 digits. Compare the packet counts: 1 packet for 100 semantic digits against 19 for the digital ones.

2.  Raise **Added noise amplitude** step by step and note the accuracy of both grids and the SNR.

3.  Retrain with `python3 sem3_train_task.py --k 2` and `--k 8`. How does the accuracy at low SNR change?

## Conclusion

When the receiver needs a decision rather than a copy, the link can be designed for the decision. Four learned symbols per digit gave better recognition at low SNR than 128 digital symbols, with a thirty-second of the channel symbols. This is the idea behind semantic and goal-oriented communication for machines that talk to machines.
