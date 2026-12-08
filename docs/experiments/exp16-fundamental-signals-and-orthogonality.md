# Experiment 16: Fundamental Signals and Orthogonality

## Aim

To transmit the fundamental signals (impulse, step, rectangular pulse, cosine, complex exponential and noise) over the air and observe their spectra at the receiver, and to show that orthogonal signals sent together in the same band can be separated exactly by inner products: two tones spaced by 1/*T*, and two signals sharing one carrier on the I and Q branches.

**Hardware:** Deep Radio Transmitter and Receiver, with antennas or a cable and a 30–40 dB attenuator

**Software:** Deep Radio Forge, with the flowgraphs `FSO_TX.grc` and `FSO_RX.grc`. Each has one Embedded Python block ([Experiment 1](exp01-using-the-embedded-python-block-in-deep-radio-forge.md)): the **Fundamental Signal Generator** at the transmitter and the **Orthogonality Analyzer** at the receiver.

!!! warning "Frequency"
    Both flowgraphs use **866 MHz**, inside India's 865–867 MHz licence-exempt band. Elsewhere, change it to a band you are allowed to use and keep the transmit gain low.

## Key ideas

- **A real cosine has two spectral lines, a complex exponential has one.** cos(2π*f*₀*t*) = ½·e^(j2π*f*₀*t*) + ½·e^(−j2π*f*₀*t*), so a cosine has lines at ±*f*₀, each 6 dB below the single line of a complex tone.
- **Narrow in time means wide in frequency.** An impulse has a flat spectrum. A rectangular pulse of width τ has a sinc spectrum with nulls every 1/τ.
- **Inner product:** ⟨*x*, *y*⟩ = (1/*N*) Σ *x*[*n*] *y*\*[*n*] measures how much of *y* is contained in *x*. Two signals are **orthogonal** when it is zero, so each can be recovered from a sum with one inner product.
- **Orthogonal tones:** two tones are orthogonal over a window *T* when their spacing Δ*f* is a whole multiple of **1/*T***. This is why FFT bins and OFDM subcarriers are spaced 1/*T* apart. When Δ*f T* = 1.5, the leakage between the tones is 0.21 instead of 0.
- **I/Q orthogonality:** cos and sin at the same frequency are orthogonal, so two signals can share one carrier. A receiver phase error θ mixes them: the recovered I is *I* cos θ + *Q* sin θ, and at 90° the two signals swap.
- **Frequency offset breaks orthogonality.** The two radios' crystals differ by a few kHz at 866 MHz, so the offset must be corrected first. A pilot then tracks the carrier phase, which works while the residual offset is under 1/(2*T*), i.e. 500 Hz for *T* = 1 ms.

## Flowgraphs

**FSO_TX** generates the chosen signal at 2 MS/s and shifts it 250 kHz above the carrier, clear of carrier leakage and the receiver's DC spike.

| Signal | Expected spectrum at the receiver |
|---|---|
| Complex exponential | One line at +*f*1 |
| Cosine | Two lines at ±*f*1, each 6 dB lower |
| Rectangular pulses (0.2 ms every 1 ms) | Lines every 1 kHz under a sinc envelope, nulls every 5 kHz |
| Impulse train (1 per ms) | Lines every 1 kHz, flat envelope |
| Unit step | One line at 0 Hz |
| Gaussian noise | Flat across the band |
| Two tones (Part B) | Two lines Δ*f* apart |
| I and Q (Part C) | Pilot at 0 Hz and lines at ±*f*1 |

**FSO_RX** shifts the signal back down by 250 kHz plus the frequency offset correction, filters and decimates to 200 kS/s, and the analyzer shows four readings:

| Reading | Part A | Part B | Part C |
|---|---|---|---|
| 1 | Peak frequency (Hz) | \|*c*1\| | Recovered *a*I |
| 2 | Offset to correct (Hz) | \|*c*2\| | Recovered *a*Q |
| 3 | – | Δ*f T* (cycles) | Residual offset (Hz) |
| 4 | – | Isolation \|*c*2\|/\|*c*1\| (dB) | Phase error θ (°) |

Main controls: **Signal**, tone frequency **f1** (default 5 kHz), spacing **df** (1 kHz), amplitudes **a1, a2** (0.4), **aI, aQ** (0.30, 0.15) and **TX VGA gain** (20 dB) at the transmitter. At the receiver: **Analysis** (Part A/B/C), **correlation window T** (0.5, 1 or 2 ms), **frequency offset correction**, **phase error θ** and **RX gain**.

## Procedure

### Part A: Fundamental signals over the air

1.  Connect the radios by cable and attenuator, or place them a few metres apart with antennas. Open `FSO_TX.grc` and `FSO_RX.grc` in Deep Radio Forge and set the TX VGA gain to about 20 dB.
2.  Run the receiver, then the transmitter. Set **Signal** to **Complex exponential** (f1 = 5 kHz) and **Analysis** to **Part A**.
3.  Add Reading 2 to the **Frequency offset correction** and repeat until it is within ±20 Hz. Note this value; Parts B and C need it.
4.  Step through the signals in the table and compare each received time and spectrum display with the expected spectrum.
5.  With the cosine, confirm the two lines at ±5 kHz, each about 6 dB below the complex tone. With the rectangular pulses, relate the 1 kHz line spacing and 5 kHz nulls to the 1 ms period and 0.2 ms width.

### Part B: Orthogonality of two tones

1.  Set **Signal** to **Two tones** (f1 = 5 kHz, df = 1 kHz, a1 = a2 = 0.4) and **Analysis** to **Part B** with T = 1 ms. Use the same f1 and df at the receiver.
2.  Set a1 = 0. Reading 1 should fall to the noise floor while Reading 2 stays the same. Record the isolation (Reading 4).
3.  With a1 = 0, step df from 250 Hz to 4 kHz in 250 Hz steps on both sides. Record the leakage and check that it is zero only at whole values of Δ*f T*.
4.  With df = 1 kHz, change T to 0.5 ms and 2 ms. Explain why 1 kHz is orthogonal for 1 ms and 2 ms but not for 0.5 ms.
5.  Move the frequency offset correction 100 Hz, then 300 Hz, off the correct value and record the leakage.

### Part C: Two signals on one carrier

1.  Restore the frequency correction. Set **Signal** to **I and Q** (f1 = 5 kHz, aI = 0.30, aQ = 0.15) and **Analysis** to **Part C** with T = 1 ms and θ = 0°.
2.  Check that Readings 1 and 2 are close to 0.30 and 0.15, and that each follows only its own control when you change aI or aQ, even though both tones are at the same frequency.
3.  Step θ from 0° to 180° in 15° steps and record Readings 1 and 2. Note where the Q reading vanishes and where I and Q swap.
4.  Move the frequency offset correction 200 Hz, then 800 Hz, away. The pilot tracks the first but not the second.

## Description

The received spectra show the time–frequency pairs directly: one line for a complex exponential, two for a cosine, a sinc envelope for rectangular pulses, and a flat spectrum for impulses and noise.

In Part B, tones spaced by a whole multiple of 1/*T* are separated almost perfectly. A simulated link gives about **50 dB** of isolation, limited by noise. At Δ*f* = 1.5 kHz the isolation drops to about **13.5 dB**. The same spacing can be orthogonal over one window and not another.

In Part C, two tones at the same frequency are recovered separately once the pilot removes the carrier phase. A phase error mixes them: at θ ≈ 30° the recovered Q almost vanishes, and at 90° I and Q swap. A residual offset of 200 Hz is tracked, but 800 Hz is outside the ±500 Hz range for *T* = 1 ms.

These ideas underlie the FFT, the matched filter, [QPSK](exp08-qpsk-transmission-reception-and-ber-analysis.md) (two bits per symbol on orthogonal I and Q) and OFDM ([5G signals](exp12-5g-signal-generation-and-transmission.md)).

!!! note
    The figures quoted above come from a simulation of the link. Your measured values will depend on the radios, distance and gain settings.
