# Experiment 17: Matched Filtering and Detection of a BPSK Symbol

## Aim

To transmit single BPSK symbols with a chosen pulse shape from the Deep Radio<sup>®</sup> Transmitter, receive them with the Deep Radio<sup>®</sup> Source, and detect each bit with a matched filter, a pilot-based phase reference and a sign decision, observing how the choice of receive filter affects the signal-to-noise ratio at the sampling instant.

## What you will learn

-   How a bit is carried by a BPSK symbol: +*p*(*t*) for bit 1 and −*p*(*t*) for bit 0

-   What the pulse shape *p*(*t*) is, and how rectangular, half-sine and root-raised cosine pulses differ

-   What a matched filter is, why it maximises the signal-to-noise ratio, and where to sample its output

-   How the matched-filter SNR gain grows with the number of samples per symbol

-   How a known pilot symbol removes the unknown carrier phase, so that the bit is the sign of one number

-   How to measure and correct the frequency offset between the transmitter and the receiver

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and a receiving SDR (the Deep Radio<sup>®</sup> Source), with antennas or a cable and a 30–40 dB attenuator. **Software:** Deep Radio<sup>®</sup> Forge with the Deep Radio<sup>®</sup> blocks, and the two flowgraphs `BPSK_MF_TX.grc` and `BPSK_MF_RX.grc`. Both use a shared Python Module block, `bpsk_pulses`, which defines the pulse shapes and the receive filters.

## Procedure

1.  Open both flowgraphs. Set the **Symbol duration T** to 50 µs on both, the **Pulse shape** to Rectangular, and the **Receive filter** to Matched to rectangular. Set both centre frequencies to 866 MHz and a low TX gain.

2.  Run the receiver, then the transmitter. Set the **Transmit mode** to Continuous. Read the **Residual frequency offset** display and add it to the **Frequency offset correction** slider; repeat until the residual is within a few hundred hertz of 0. The received spectrum should then show the symbol band centred on 0 Hz.

3.  Return the transmitter to **Single symbol on each SEND click** and set the **Data bit** to bit 1. Press **SEND**. On the receiver time sink, the red \|*r*(*t*)\| shows two pulses 2*T* apart, and the blue \|*y*(*t*)\| shows two triangular peaks, one symbol later. The constellation point should move to the right (+I), and the Detection box should report last bit 1.

4.  Set the **Data bit** to bit 0 and press SEND. The constellation point moves to the left (−I) and the detected bit is 0. Move the **Phase rotation** slider: the raw I and Q traces change, but the corrected constellation point and the detected bit do not.

5.  Set the **Data bit** to alternate and press SEND several times. Check that the last eight bits read 1 0 1 0 1 0 1 0.

6.  Change the pulse shape to Half-sine and then RRC, each time with the matched receive filter. Compare the transmitted spectra: the RRC spectrum is the narrowest and has the lowest side lobes. Note that for RRC the filter peak comes 6*T* after the start of the pulse.

7.  Set the pulse to RRC and slowly raise the **Added noise amplitude** until the \|*y*(*t*)\| peaks are barely above the noise. Then switch the Receive filter between Matched to RRC, Boxcar too short, Boxcar too long and No filter, pressing SEND several times with each. Note which filters still give the correct bits.

8.  With the matched filter, try T = 12.5 µs and T = 100 µs at the same noise level. Read the SNR gain in the **Matched filter** label and observe that the longer symbol is detected more reliably.

## Conclusion

A BPSK symbol is a pulse sent with a positive or negative sign. The best receiver filters it with the time-reversed pulse, the matched filter, and samples the output at its peak, which maximises the signal-to-noise ratio. A known pilot symbol before the data removes the unknown carrier phase, so the bit is simply the sign of Re{*y*~d~ *y*~p~^\*^}. Correcting the frequency offset between the two radios keeps the symbol inside the matched filter and the phase steady between pilot and data.
