# Experiment 22: QPSK Transmission, Reception and BER Analysis

## Aim

To transmit and receive QPSK-modulated signals, observe the decoded data and analyse the Bit Error Rate (BER) using the QPSK Receiver tool in the WiGuy platform.

## Part A: QPSK Transmission

1.  Open **Files** and go to the folder `Documents-CRL/QPSK_Transmitter`.

2.  Open `QPSK_TX.grc` with Deep Radio<sup>®</sup> Forge.

<figure markdown>
![QPSK transmitter flowgraph in Deep Radio® Forge](images/exp22-fig1.webp)
<figcaption>Figure 22.3: QPSK transmitter flowgraph in Deep Radio<sup>®</sup> Forge</figcaption>
</figure>

3.  Click the **QPSK Source** block, open its properties and choose the source file.

<figure markdown>
![Selecting the source file in the QPSK Source block](images/exp22-fig2.webp)
<figcaption>Figure 22.4: Selecting the source file in the QPSK Source block</figcaption>
</figure>

4.  Check that the **Deep Radio<sup>®</sup> Sink** block is enabled. It sends the signal to the SDR of the Deep Radio<sup>®</sup> Transmitter.

-   **Note:** Only one sink block should be enabled at a time. If the flowgraph contains any other SDR sink block, disable it.

5.  Run the flowgraph.

## Part B: QPSK Reception

1.  Open the terminal and run the command `startWiGuy`.

2.  The **WiGuy Launcher** window appears.

3.  Click the **QPSK Receiver** button.

4.  The QPSK Receiver Monitor window opens.

<figure markdown>
![QPSK Receiver Monitor window](images/exp22-fig3.webp)
<figcaption>Figure 22.5: QPSK Receiver Monitor window</figcaption>
</figure>

**Alternative:** open the folder `Documents-WiGuy/QPSK_Receiver`, open a terminal there and run `python3 qpskGui.py`.

<figure markdown>
![QPSK Receiver Monitor window opened with qpskGui.py](images/exp22-fig4.webp)
<figcaption>Figure 22.6: QPSK Receiver Monitor window opened with qpskGui.py</figcaption>
</figure>

### Using the QPSK Receiver Tool

1.  Click **Start Monitoring** to begin live monitoring of the BER values and decoded ASCII output.

2.  Click **Start QPSK Receiver**. The receiver flowgraph starts receiving QPSK signals.

3.  Observe the outputs:

-   **BER Output** panel: live Bit Error Rate values.

-   **Decoded ASCII Output** panel: the recovered transmitted data.

1.  Click **Clear Output** to clear earlier BER and decoded-data logs.

2.  Click **Stop** to end monitoring.

## Description

This experiment demonstrates real-time QPSK transmission, reception and monitoring using SDR. The receiver demodulates the QPSK symbols, calculates the BER and reconstructs the transmitted ASCII data.

The monitoring interface continuously shows BER measurements and the decoded payload, so signal quality and communication performance can be studied in real time.
