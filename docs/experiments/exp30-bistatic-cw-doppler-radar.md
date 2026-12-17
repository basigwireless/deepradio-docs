# Experiment 30: Bistatic CW Doppler Radar

!!! info "From the book"
    Part VIII, Radar and Wireless Sensing. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To build a continuous-wave (CW) Doppler radar from two separate radios, a transmitter that sends one steady tone and a receiver a few metres away, and to see people, a fan and cars move on a Doppler spectrogram: how the speed of a reflector shifts the frequency of its echo, why the tone that arrives straight from the transmitter is the best reference the receiver can have, and how echoes 20 to 50 dB weaker than that tone are separated from it.

## What you will learn

-   The Doppler shift of an echo, and how it depends on the geometry when transmitter and receiver are apart (bistatic radar)

-   Why two radios with separate oscillators can still measure a few hertz: the direct path carries the same frequency errors as the echoes

-   How a phase-locked loop, a clutter filter and a short-time FFT turn the received tone into a Doppler spectrogram

-   The trade between Doppler resolution and time resolution, and how phase noise limits what can be seen near 0 Hz

-   What a walking person, a rotating fan and a passing car look like on a Doppler spectrogram (micro-Doppler)

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and Receiver with their antennas, 1–3 m apart; or nothing for the simulation. **Software:** YESDR Studio with the Deep Radio<sup>®</sup> blocks and the flowgraphs `DOPPLER_TX.grc`, `DOPPLER_RX.grc` and `DOPPLER_SIM.grc`. Use only 865–867 MHz and a low TX gain.

## The flowgraphs

### Transmitter: DOPPLER_TX

A **Signal Source** makes one complex tone, **Tone offset** (default 100 kHz) from the centre frequency, away from the DC spike and LO leakage of both radios. A **Multiply Const** (0.7 × **Transmit**) and the **Deep Radio<sup>®</sup> Sink** (2 MS/s) follow, with a spectrum display.

### Receiver: DOPPLER_RX

The **Deep Radio<sup>®</sup> Source** (1.92 MS/s) feeds a **Frequency Xlating FIR Filter**, which shifts the tone offset plus the **Coarse frequency correction** to 0 Hz, low-passes to ±16 kHz and decimates by 48 to 40 kHz. The **CW Doppler Radar Receiver**, an Embedded Python block, then:

1.  **finds the direct path:** the strongest line in 1 s of input, which must stand 25 dB above the rest (it searches again if the line is lost);

2.  **brings it to 0 Hz** and decimates to 200 Hz in two stages (40 kHz → 2 kHz → 200 Hz, flat to ±62 Hz);

3.  **locks onto it** with a second-order PLL (bandwidth **Reference loop bandwidth**); the frequency the loop finds is handed back to the first mixer, so the direct path stays at 0 Hz in the filters as the radios drift;

4.  **removes the clutter** (high-pass, **Clutter filter**) and divides by the direct-path amplitude;

5.  **computes a spectrum** every 80 ms (128 points, Hann window) and finds the strongest echo that stands **Detection** dB above its background: the median of the neighbouring bins on both sides, or, below 10 Hz where the phase-noise skirt is steep, the level of that bin over the last seconds.

The spectra go to a **QT GUI Time Raster Sink** (the spectrogram, 12 s, newest row at the bottom); the Doppler shift, speed and level of the strongest echo to a **QT GUI Number Sink** and a 20-second plot; the status to the **Radar** box. A spectrum of the 40 kHz input shows the direct path as the tall line. The block’s core, in short:

```python
r = v * exp(-1j * th)                  # remove the phase of the direct path
e = angle(r)                           # the direct path should be at phase 0
om += ki * e;  th += om + kp * e       # second-order loop: frequency and phase
mean += a_c * (r - mean)               # what stands still (0.5 Hz)
out = (r - mean) / amp                 # what moves, in units of the direct path

F = fftshift(fft(last_128 * hann))     # every 16 samples (80 ms)
dBc = 10 * log10(abs(F)**2 / sum(hann)**2)
speed = f_D * wavelength / 2
```

### Simulation: DOPPLER_SIM

The **CW Doppler Scene Simulator** replaces both radios. It computes, at 40 kHz, the direct path (amplitude 0.5), echoes from three walls and from the moving targets of the **Scene** (with Equations 30.1 and 30.4, for point scatterers), noise, and the oscillator errors that all paths share: frequency offset, drift and phase noise. The walking person is a torso (σ = 0.5 m^2^) and four limbs (0.06 and 0.10 m^2^) that swing ±0.3 and ±0.4 m at 0.9 steps per second while the person moves; the fan has three blades of 0.01 m^2^ on a radius of 0.2 m at 8 turns per second.

**Table 30.1: Flowgraphs and controls**

| **Flowgraph or control**                      | **What it does**                                                                                                                         |
|:----------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------|
| `DOPPLER_TX.grc`                              | Signal Source (one tone), Deep Radio<sup>®</sup> Sink, spectrum                                                                             |
| `DOPPLER_RX.grc`                              | Deep Radio<sup>®</sup> Receiver, Frequency Xlating FIR Filter (to 40 kHz), CW Doppler Radar Receiver, spectrogram, numbers, Doppler plot, input spectrum, status |
| `DOPPLER_SIM.grc`                             | Scene simulator and the same receiver and displays, no radios                                                                            |
| Tone offset                                   | Where the tone is, from the centre frequency; the same at both ends (default 100 kHz)                                                    |
| Coarse frequency correction                   | Moves the receiver so that the tone lands within ±15 kHz of where it is expected                                                         |
| Reference                                     | Direct path (locked loop), or none: the frequency stays as found at the start                                                            |
| Reference loop bandwidth                      | How fast the loop follows the direct path (default 1 Hz)                                                                                 |
| Clutter filter                                | Below this frequency everything is removed (default 0.5 Hz)                                                                              |
| Detection                                     | How far above its background an echo must stand (default 13 dB)                                                                          |
| Spectrogram from, to                          | Colour scale of the spectrogram in dBc (set before running)                                                                              |
| Scene, walking speed, TX to RX distance (SIM) | What moves, and the geometry                                                                                                             |
| Oscillators (SIM)                             | Frequency offset, drift (Hz/s) and phase noise (dBc/Hz at 10 Hz)                                                                         |

## Procedure

### Part A: In the simulation

1.  Run `DOPPLER_SIM.grc` with the scene **Person walking to and fro**. After 1 s the status reads LOCKED. Watch the spectrogram: when does the Doppler shift change sign? Read the highest Doppler shift of the torso and compute the speed with Equation (30.2) for β ≈ 0. Change the walking speed and repeat.

2.  Choose **Person walking + table fan**. Where are the lines of the fan, and why are they lines and not a band? (Three blades at 8 turns per second.)

3.  Choose **Person crossing between TX and RX**. What happens to the Doppler shift when the person is on the baseline, although walking fastest there?

4.  Choose **Car passing 6 m away**. Read the Doppler shift while the car approaches and while it leaves, and the speed. Why does it change sign quickly when the car is nearest?

5.  Choose **Empty room**, then set **Reference** to None. What appears? Increase the drift, then set the reference back. Raise the phase noise from −60 to −40 dBc/Hz: what happens near 0 Hz, and to the walking person?

### Part B: With the radios

1.  Place the two antennas 1–3 m apart, both facing the room. Run `DOPPLER_TX.grc` and `DOPPLER_RX.grc` at 866 MHz with the same tone offset. Start with a TX gain of 0–10 dB and an RX gain of 20 dB: the direct path must not overload the Deep Radio<sup>®</sup> Receiver: keep the level that the status shows between about −40 and −10 dBFS. If the status keeps SEARCHING, set the coarse frequency correction so that the tone is in the middle of the input spectrum.

2.  Stand still 3 m in front of the antennas: the spectrogram should be empty apart from 0 Hz. Then walk towards the antennas and away. Note the Doppler shift, speed and level. Repeat at 1.5 m and 6 m.

3.  Wave a hand 50 cm from the receiving antenna; switch on a fan; let someone walk through the line between the two antennas. Compare with Part A.

4.  Change the distance between the antennas, then point them in different directions. How do the direct-path level and the echo levels change?

**Table 30.2: Your measurements**

| **Target**            | **Doppler shift (Hz)** | **Speed (m/s)** | **Echo level (dBc)** | **Remarks** |
|:----------------------|:-----------------------|:----------------|:---------------------|:------------|
| Walking towards, 3 m  |                        |                 |                      |             |
| Walking away, 3 m     |                        |                 |                      |             |
| Walking, 6 m          |                        |                 |                      |             |
| Hand waving           |                        |                 |                      |             |
| Fan                   |                        |                 |                      |             |
| Crossing the baseline |                        |                 |                      |             |

## Conclusion

A CW Doppler radar needs only one tone. Every echo comes back shifted by *f*~D~ = −(1/λ) d(*R*~t~ + *R*~r~)/d*t*: 5.8 Hz per m/s at 866 MHz when the radios are close together, less by cos β/2 when they are apart, and zero across the baseline. Two radios with their own oscillators measure these few hertz because the direct path carries the same frequency errors as the echoes: locked onto it, the receiver sees the echoes relative to it, removes everything that stands still, and shows the rest on a Doppler spectrogram with a resolution of 1.6 Hz every 80 ms. People, fans and cars each have their own signature on it. What a CW radar cannot measure is range: one tone has no time structure to time the echo with. An FMCW radar sweeps the frequency of its tone to measure both.
