# Experiment 32: Live Channel Prediction using Machine Learning

## Aim

To predict the wireless channel in real time using machine learning on live signals captured with the receiver SDR.

**Hardware:** Deep Radio<sup>®</sup> Receiver

## Procedure

1.  Open the terminal and run the command `startWiGuy`.

2.  The **WiGuy Launcher** window appears.

3.  Click the **Channel Prediction (ML)** button.

4.  The Live Channel Prediction window opens.

<figure markdown>
![Live Channel Prediction window](images/exp32-fig1.webp)
<figcaption>Figure 32.1: Live Channel Prediction window</figcaption>
</figure>

### Using the Channel Prediction Tool

1.  Enter the SDR parameters:

-   Center Frequency

-   Sample Rate

-   Gain

1.  Configure the prediction parameters:

-   Frame Size

-   Hop Size

-   Prediction Horizon

-   Window Size

-   Retrain Interval

1.  Click **Run Channel Prediction**.

2.  The system starts capturing live RF samples from the receiver SDR.

3.  The machine learning model processes the incoming data and predicts future channel conditions in real time.

4.  Prediction results and channel activity are shown continuously in the terminal window.

## Description

This experiment demonstrates real-time wireless channel prediction using machine learning and SDR. The receiver SDR captures live RF data, which is processed frame by frame.

Configurable frame processing, sliding windows and retraining intervals let the system continuously estimate and predict channel behaviour, enabling adaptive analysis of the RF environment.
