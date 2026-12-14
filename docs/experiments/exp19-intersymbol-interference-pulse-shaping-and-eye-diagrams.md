# Experiment 19: Intersymbol Interference, Pulse Shaping and Eye Diagrams

## Aim

To transmit a continuous stream of BPSK symbols over the air with different pulse shapes (square, sinc, raised cosine and root raised cosine), to observe intersymbol interference (ISI) at the receiver with eye diagrams, and to measure how the pulse shape, the roll-off factor, the receive filter, a band-limiting channel and a multipath echo affect the eye opening, the occupied bandwidth and the bit error rate.

## What you will learn

-   What intersymbol interference is, and how band-limiting filters and multipath delay spread cause it

-   The trade-off between symbol rate and bandwidth for square, sinc and raised cosine pulses

-   The Nyquist criterion for zero ISI, and why the sinc pulse needs the least bandwidth but cannot be used as it is

-   How the roll-off factor α of a raised cosine pulse sets the occupied bandwidth Rs(1 + α)

-   Why the raised cosine response is split into two root raised cosine filters, one at the transmitter and one at the receiver

-   How to read an eye diagram, and how the eye opening relates to ISI, noise margin and timing sensitivity

-   How truncating a pulse to a finite number of symbols brings back some ISI

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and a receiving SDR (the Deep Radio<sup>®</sup> Source), with antennas or a cable and a 30–40 dB attenuator. **Software:** Deep Radio<sup>®</sup> Forge with the Deep Radio<sup>®</sup> blocks and SciPy, and the two flowgraphs `ISI_TX.grc` and `ISI_RX.grc`. Each contains one Embedded Python block ([Experiment 1](exp01-using-the-embedded-python-block-in-deep-radio-forge.md)): the **Pulse-Shaped Symbol Generator** at the transmitter and the **Eye and ISI Analyzer** at the receiver. Experiments 17 and 18 looked at a single symbol on its own; this experiment sends symbols back to back, which is where ISI appears.

## Procedure

### Part A: Set up the link

1.  Connect the radios by cable and attenuator, or place them a few metres apart with antennas. Open `ISI_TX.grc` and `ISI_RX.grc`, check that both use 866 MHz, and set the TX VGA gain to about 20 dB.

2.  Set the transmitter Pulse shape to **Unmodulated carrier** and the receiver Analysis to **Frequency offset**. Run both. Add Reading 1 to the **Frequency offset correction**, and repeat until Reading 1 is within about ±100 Hz.

3.  Set the Pulse shape to **Root raised cosine**, α = 0.35, span 8, 10 kBd, and the receiver Analysis to **Eye and ISI** with the receive filter **Matched to RRC** and the same α and span. The eye should be wide open and the bit error rate 0. Reading 5 should settle near 0 Hz and follow any slow drift.

4.  If the eye is a tangle of curves instead of an eye, check first that the **Symbol rate** is the same on both flowgraphs: the two flowgraphs run on different machines and their controls are not linked. Reading 4 is a quick check: with RRC and α = 0.35 it should be about 1.16*R*~s~ (11.6 kHz at 10 kBd); about 23 kHz or 5.8 kHz means the transmitter is at 20 or 5 kBd. Then check that the pulse, α and span match, that Reading 5 is well inside ±10 kHz (if not, repeat step 2), and that the signal is centred in the 240 kS/s spectrum.

5.  The flowgraph `ISI_LOOPBACK.grc` joins the same two Embedded Python blocks through a simulated channel (frequency offset, noise and the 2 to 1.92 MS/s rate change) with no radios. It shows what the eye should look like, and is useful for preparing the experiment. A message such as `[R82XX] PLL not locked!` from the RTL-SDR means that its tuner did not lock to the requested frequency; restart the receiver or tune a little away from 866 MHz on both radios.

### Part B: Pulse shapes, bandwidth and the eye

1.  Compare the transmitter spectra of the square, sinc, RC and RRC pulses at 10 kBd. For each, record the 99 % bandwidth (Reading 4) and compare with 2*R*~s~ for the square pulse’s main lobe, *R*~s~ for the sinc, and Equation (19.7) in the book for RC and RRC.

2.  With the RRC pulse, set the receive filter to **None**. Capture the eye and record Readings 1 and 2. Then select **Matched to RRC** and record them again. Explain the difference using Figure 19.3 in the book.

3.  With no receive filter, transmit the RC pulse and then the sinc pulse. Both eyes should be open at the sampling instant. Compare how quickly each eye closes away from the centre.

4.  Transmit the square pulse with no receive filter and then with **Matched to square (I&D)**.

5.  With RRC at both ends, set α to 1.0, 0.5, 0.35, 0.2 and 0.1 (on both flowgraphs). Record the 99 % bandwidth and the eye opening for each and plot the bandwidth against α. Then repeat α = 0.1 with spans of 4, 8 and 16 symbols.

6.  Change the symbol rate to 5 kBd and 20 kBd on both flowgraphs and check that the bandwidth scales with *R*~s~.

### Part C: ISI from the channel

1.  Transmit the square pulse, with the I&D receive filter. Lower the **Band-limit filter cutoff** from 30 kHz to 10, 6, 4 and 2 kHz. Record the eye opening and the bit error rate at each step, and note the cutoff (as a fraction of *R*~s~) at which bit errors appear without any added noise.

2.  Switch to RRC with the matched filter and the band limit off. Set the echo gain to 0.5 and the echo delay to 0, 0.25, 0.5, 0.75, 1, 1.5 and 2 symbols. Record the eye opening for each and plot it against the delay. Explain why short delays do little harm.

3.  With an echo of 0.5 at 1 symbol, compare the eye with Figure 19.6 in the book and explain why it has four levels instead of two.

### Part D: ISI and noise

1.  Return to RRC at both ends with no channel impairments. Lower the **Added noise SNR** from 60 dB to −8, −10, −12 and −14 dB, waiting a few seconds at each step for the bit error rate to settle. Convert each SNR to *E*~s~/*N*~0~ with Equation (19.10) in the book and plot the measured error rates against Equation (19.9) in the book.

2.  Repeat with the receive filter set to None, raising the SNR by about 13 dB so that the error rate is still measurable. How much more SNR does the receiver without a matched filter need for the same error rate?

3.  With the matched filter at an SNR of −8 dB, add an echo of 0.5 at 1 symbol. Explain the increase in the error rate with Equation (19.3) in the book.

## Conclusion

Symbols sent back to back interfere with one another unless the overall pulse passes through zero at every other sampling instant. The sinc pulse achieves this in the minimum, Nyquist bandwidth of *R*~s~/2, but it is impractical; the raised cosine pulse trades a fraction α of extra bandwidth for fast-decaying tails, and splitting it into transmit and receive root raised cosine filters gives zero ISI together with matched filtering. Over the air, the eye diagram showed the ISI of an unmatched RRC pulse disappear with the matched filter, the bandwidth grow as *R*~s~(1 + α), and band-limited and multipath channels close the eye when their impulse response is comparable to the symbol period.

## Further reading

C. Langton, *Intersymbol Interference (ISI) and Raised Cosine Filtering*, Complex to Real tutorial series, complextoreal.com (https://complextoreal.com/wp-content/uploads/2013/01/isi.pdf).
