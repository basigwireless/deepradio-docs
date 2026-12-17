# Experiment 15: Matched-Filter Detection of BPSK Symbols

!!! info "From the book"
    Part VI, Digital Communications. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To transmit single BPSK symbols with a chosen pulse shape from the Deep Radio<sup>®</sup> Transmitter, receive them with the Deep Radio<sup>®</sup> Source, and detect each bit with a matched filter, a pilot-based phase reference and a sign decision, observing how the choice of receive filter affects the signal-to-noise ratio at the sampling instant.

## What you will learn

-   How a bit is carried by a BPSK symbol: +*p*(*t*) for bit 1 and −*p*(*t*) for bit 0

-   What the pulse shape *p*(*t*) is, and how rectangular, half-sine and root-raised cosine pulses differ

-   What a matched filter is, why it maximises the signal-to-noise ratio, and where to sample its output

-   How the matched-filter SNR gain grows with the number of samples per symbol

-   How a known pilot symbol removes the unknown carrier phase, so that the bit is the sign of one number

-   How to measure and correct the frequency offset between the transmitter and the receiver

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver (the Deep Radio<sup>®</sup> Source), with antennas or a cable and a 30–40 dB attenuator. **Software:** YESDR Studio with the Deep Radio<sup>®</sup> blocks, and the two flowgraphs `BPSK_MF_TX.grc` and `BPSK_MF_RX.grc`. Both use a shared Python Module block, `bpsk_pulses`, which defines the pulse shapes and the receive filters.

## The flowgraphs

### Transmitter: BPSK_MF_TX

Figure 15.6 is the transmitter flowgraph. The **BPSK Symbol Sender** is an Embedded Python block that outputs zeros (nothing is transmitted) until the SEND button is pressed; each press queues one frame, the vector `tx_vec` built by `bpsk_pulses.tx_vector()` from the chosen data pattern, pulse shape and symbol duration. In continuous mode the frame is repeated every 1 ms. The baseband frame is multiplied by a 250 kHz complex **Signal Source** to shift it away from the centre, scaled by 0.7 with **Multiply Const**, and sent to the **Deep Radio<sup>®</sup> Sink** at 866 MHz and 2 MS/s. A **QT GUI Time Sink** shows the real part and magnitude of the last transmitted frame, and a **QT GUI Frequency Sink** shows the transmitted spectrum.

![Transmitter flowgraph (BPSK_MF_TX)](images/exp15-fig1.webp)

*Figure 15.6: Transmitter flowgraph (BPSK_MF_TX)*

The frame is built in the shared Python Module block:

```python
def tx_vector(pattern, shape, sps, period):
    """One frame per bit: a pilot +p(t), then +p(t) for bit 1 or -p(t)
    for bit 0, PILOT_GAP*T later. pattern 0: bit 1, 1: bit 0, 2: 1,0,1,0..."""
    p = pulse(shape, sps)
    d = PILOT_GAP * sps
    frame = np.zeros(period, dtype=complex)
    frame[:len(p)] += p                      # pilot
    bits = [[1], [0], [1, 0]][pattern]
    frames = []
    for b in bits:
        f = frame.copy()
        f[d:d + len(p)] += (1 if b else -1) * p   # data symbol
        frames.append(f)
    return np.concatenate(frames).tolist()
```

### Receiver: BPSK_MF_RX

Figure 15.7 is the receiver flowgraph. The **Deep Radio<sup>®</sup> Source** delivers IQ samples at 1.92 MS/s. A **DC Blocker** removes the DC offset, and a **Multiply** by a **Signal Source** at −(250 kHz + correction) brings the symbol to 0 Hz; with the default correction of −16 kHz the tone is at −234 kHz. A **Noise Source** can add extra Gaussian noise through the **Add** block, to test detection at lower SNR, and a **Multiply Const** applies a display-only phase rotation. The main path then goes through the matched filter, a **Decimating FIR Filter** with taps `rx_taps`, chosen by the Receive filter control.

![Receiver flowgraph (BPSK_MF_RX)](images/exp15-fig2.webp)

*Figure 15.7: Receiver flowgraph (BPSK_MF_RX)*

The receive filters are made by `rx_taps()` from the same module, using Equation (15.3):

```python
def rx_taps(rxf, sps):
    """0-2 matched to rect / half-sine / RRC, 3 boxcar T/4, 4 boxcar 4T, 5 none.
    Normalised so a received A*p(t) gives a peak of A."""
    p = [pulse(0, sps), pulse(1, sps), pulse(2, sps),
         np.ones(max(sps // 4, 1)), np.ones(4 * sps), np.ones(1)][rxf]
    return (p[::-1] / np.sum(p ** 2)).tolist()
```

The filter output goes to the **BPSK Pilot Detector**, an Embedded Python block. It waits until \|*y*\| crosses the detection threshold, takes the largest \|*y*\| in the next 2*T* as the pilot peak, looks for the data peak 2*T* later (allowing ±*T*/4 for timing error), applies Equations (15.6) and (15.7), and holds the corrected value *z* on its output. Every few milliseconds it publishes a text line with the number of bits detected, the last bit and the last eight bits, which a **QT GUI Message Edit Box** displays. The core of the detector is:

```python
# pilot peak: largest |y| in the 2T after the threshold crossing
kp = i + int(np.argmax(np.abs(self.buf[i:i + 2 * S])))
# data peak: D = gap*sps samples later (allow a small timing error)
lo = kp + D - S // 4
kd = lo + int(np.argmax(np.abs(self.buf[lo:lo + S // 2 + 1])))
yp, yd = complex(self.buf[kp]), complex(self.buf[kd])
z = yd * np.conj(yp) / max(abs(yp), 1e-12)     # phase removed
bit = 1 if z.real > 0 else 0
```

A **Keep 1 in N** (N = 1920, one value per millisecond) feeds the detector output to a **QT GUI Constellation Sink**. Two **QT GUI Time Sinks** show \|*r*(*t*)\| (received, red) against \|*y*(*t*)\| (filter output, blue), and the I and Q of *y*(*t*) with the pilot peak and the data peak 2*T* later; both are triggered at the detection level so each frame appears at the same place. A **QT GUI Frequency Sink** shows the baseband spectrum.

The lower branch estimates the residual frequency offset with Equation (15.8): a **Low Pass Filter** (100 kHz) keeps the symbol band, **Multiply Conjugate** with a one-sample **Delay** gives *r*\[*n*\] *r*^\*^\[*n* − 1\], a **Moving Average** over 10 ms (19 200 samples) smooths it, **Keep 1 in N** reduces the rate, **Complex to Arg** takes the angle, and **Multiply Const** by *f*~s~/2π = 305 577 converts it to hertz for the **QT GUI Number Sink**.

**Controls of the two flowgraphs**

| **Control**                      | **Options / range**                                            | **Meaning**                                                        |
|:---------------------------------|:---------------------------------------------------------------|:-------------------------------------------------------------------|
| Data bit (TX)                    | bit 1, bit 0, alternate 1 0 1 0                                | Data symbol sent after the +p(t) pilot.                            |
| Pulse shape p(t) (TX)            | Rectangular, half-sine, RRC (α 0.35)                           | Shape of the pilot and data pulses.                                |
| Symbol duration T (TX and RX)    | 12.5, 25, 50, 100 µs                                           | Must be set the same at both ends; sets sps.                       |
| Transmit mode (TX)               | Single symbol per SEND, or continuous                          | Continuous repeats the frame every 1 ms for frequency calibration. |
| SEND (TX)                        | push button                                                    | Transmits one frame in single-symbol mode.                         |
| Centre frequency                 | 70 MHz – 1.7 GHz (866 MHz)                                     | Carrier frequency of both radios.                                  |
| TX VGA gain / RX gain            | 0 – 47 dB / 0 – 49 dB                                          | Transmit and receive gain.                                         |
| Receive filter h(t) (RX)         | matched to rect, half-sine or RRC; boxcar T/4; boxcar 4T; none | Filter before the detector.                                        |
| Added noise amplitude (RX)       | 0 – 1                                                          | Extra Gaussian noise to lower the SNR.                             |
| Frequency offset correction (RX) | −50 to +50 kHz (−16 kHz)                                       | Tuning correction between the two radios.                          |
| Phase rotation (RX)              | −180° to +180°                                                 | Rotates the display only; the pilot removes the phase.             |
| Detection / trigger level (RX)   | 0 – 1 (0.02)                                                   | Threshold on \|y\| for the detector and the time sinks.            |

If the Receive filter control of your copy shows only three options, open the chooser block and set **Num Options** to 6 to enable the boxcar and no-filter choices.

**Transmitting legally.** As in [Experiment 8](exp08-occupied-bandwidth-of-a-transmitted-signal.md), the 865–867 MHz band is licence-exempt in India for low-power short-range devices. Keep the transmit gain low, or connect the two radios by a cable with a 30–40 dB attenuator.

### How the receiver works, step by step

The receiver of Figure 15.7 runs at 1.92 MS/s. A frame is two pulses: the pilot +*p*(*t*) and, 2*T* later, the data pulse ±*p*(*t*) (Equation 15.1). The receiver has to find the frame, sample the two pulses at their peaks, and decide the sign of the data pulse relative to the pilot.

**Step 1 – Capture and DC removal (Deep Radio<sup>®</sup> Source, DC Blocker).** The source delivers samples at 1.92 MS/s, so a symbol of duration *T* lasts sps = *T* × 1.92 MS/s samples (Equation 15.2): 24, 48, 96 or 192 samples for *T* = 12.5, 25, 50 or 100 µs. The DC Blocker removes the receiver’s DC offset.

**Step 2 – Shift to 0 Hz (Signal Source, Multiply).** The symbol arrives 250 kHz from the receiver’s centre, plus the crystal offset between the two radios. Multiplying by a complex tone at −(250 kHz + correction) moves it to 0 Hz; with the default correction of −16 kHz the tone is at −234 kHz.

**Step 3 – Test noise and display rotation (Noise Source, Add, Multiply Const).** Optional Gaussian noise is added here to lower the SNR, and the phase rotation control turns the constellation display. Neither is needed for normal reception.

**Step 4 – Matched filter (Decimating FIR Filter).** The filter with taps rx_taps (Equation 15.3) is the time-reversed pulse, normalised so that a received pulse *A p*(*t*) gives a peak of *A*. Its output *y*(*t*) has a peak at the end of each pulse; the noise is averaged over the whole pulse, which raises the SNR by the gain *G* of Equation (15.4). Choosing a boxcar or no filter shows how much SNR is lost without the matched filter.

**Step 5 – Finding the frame (BPSK Pilot Detector).** The detector waits until \|*y*\| exceeds the detection level. The largest \|*y*\| within the next 2*T* is the pilot peak *y*~p~; the largest \|*y*\| within ±*T*/4 of the point 2*T* later is the data peak *y*~d~. Searching for the peak, instead of sampling at a fixed instant, makes the detector tolerant of small timing errors.

**Step 6 – Removing the phase and deciding (Equations 15.6 and 15.7).** Both peaks carry the same unknown carrier phase θ (Equation 15.5), so multiplying the data peak by the conjugate of the pilot peak cancels it, and the sign of the real part gives the bit.

**Worked example.** Suppose the carrier phase is θ = 120° and a 0 is sent. Then *y*~p~ = *A e*^*j*120°^ and *y*~d~ = −*A e*^*j*120°^. Deciding *y*~d~ directly would give Re{*y*~d~} = −*A* cos 120° = +0.5*A*, the wrong bit. With the pilot, *z* = *y*~d~ *y*~p~^\*^/\|*y*~p~\| = −*A*, so Re{*z*} \< 0 and the bit is correctly decided as 0.

**Step 7 – Residual frequency offset.** If a frequency offset Δ*f* remains, the data peak has turned by 2πΔ*f* · 2*T* relative to the pilot. The decision stays correct while this turn is less than 90°:

$$|Δf| < \frac{1}{8T}\tag{15.9}$$ which is 1.25 kHz for *T* = 100 µs and 10 kHz for *T* = 12.5 µs. The lower branch measures the residual offset with Equation (15.8), averaged over 10 ms, and the Number Sink displays it; add it to the Frequency offset correction until the display is close to 0.

**Step 8 – Displays.** Keep 1 in N (N = 1920) passes one detector output per millisecond to the Constellation Sink, which shows *z* at +*A* or −*A*. The two Time Sinks are triggered at the detection level, so each frame appears at the same place: \|*r*(*t*)\| against \|*y*(*t*)\| shows the SNR gain of the matched filter, and the I and Q of *y*(*t*) show the pilot and data peaks 2*T* apart. The Message Edit Box shows the detected bits.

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
