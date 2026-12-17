# Experiment 21: Forward Error Correction: Convolutional, Turbo, Polar and LDPC Codes

!!! info "From the book"
    Part VI, Digital Communications. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To send a text file over a QPSK link protected by the four families of channel codes used in modern radio systems (convolutional, turbo, polar and LDPC codes) at code rates of 1/3, 1/2, 2/3 and 3/4, using the YESDR Studio flowgraphs `FEC_TX.grc` and `FEC_RX.grc`; to measure the bit error rate before and after decoding, the frame error rate and the energy per bit that each code needs; and to compare them with each other and with the Shannon limit.

## What you will learn

-   What a code rate is, and how *E*~b~/*N*~0~, *E*~s~/*N*~0~ and the code rate are related on a coded QPSK link.

-   Why soft-decision decoding is better than decoding hard bits, and how a receiver computes soft values (LLRs).

-   How convolutional, turbo, polar and LDPC codes encode and decode, and where each is used (Wi-Fi, LTE, 5G NR, DVB, deep space).

-   How puncturing and shortening give one code many rates.

-   What the Shannon limit is, and how close practical codes come to it.

-   How to measure coding gain, and the price of coding in bit rate and processing.

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver, with antennas a few metres apart or connected by a cable with a 30–40 dB attenuator (and more attenuation to reach the low signal levels at which codes matter). **Software:** YESDR Studio with `FEC_TX.grc`, `FEC_RX.grc` and `tx_message.txt`. [Experiment 18](exp18-qpsk-link-synchronisation-and-ber-measurement.md) should be done first: this experiment uses its receiver front end and its ideas of frames and BER, and extends its hard-decision convolutional code to four code families with soft decisions.

## The flowgraphs

`FEC_TX.grc` and `FEC_RX.grc` use the RF parts and controls of the QPSK link of [Experiment 18](exp18-qpsk-link-synchronisation-and-ber-measurement.md) (Figures 18.1 and 18.2, Tables 18.3 and 18.5). Tables 21.3 and 21.4 list what is different. The code and rate are chosen at the transmitter only; the receiver reads them from the mode word of every frame.

**Table 21.3: The coded QPSK transmitter (FEC_TX.grc)**

| **Block**                             | **What it does**                                                                                                                                                                                                                                                        |
|:--------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| File Source                           | Reads tx_message.txt over and over, with a file_start tag at the start of each pass (as in [Experiment 18](exp18-qpsk-link-synchronisation-and-ber-measurement.md)).                                                                                                                                                              |
| Coded Frame Builder (Embedded Python) | Cuts the text into frames of 50 bytes, adds the header and the CRC-32 (512 bits), encodes them with the chosen code and rate, puts the access code and the mode word in front (Table 21.1) and maps the bits to Gray-coded QPSK symbols. Encodes many frames at a time. |
| Root Raised Cosine Filter             | Interpolates by 25 and shapes the symbols (α = 0.35): 80 ksym/s in 108 kHz.                                                                                                                                                                                             |
| Multiply Const                        | 0.5, so the peaks of the shaped signal stay below 1.0.                                                                                                                                                                                                                  |
| Deep Radio<sup>®</sup> Sink, sliders              | As in [Experiment 18](exp18-qpsk-link-synchronisation-and-ber-measurement.md): carrier frequency, fine trim and TX VGA gain.                                                                                                                                                                                                      |
| Channel code, Code rate (choosers)    | None, convolutional, turbo, polar or LDPC; rate 1/3, 1/2, 2/3 or 3/4. Both can be changed while the flowgraph runs.                                                                                                                                                     |

**Table 21.4: The coded QPSK receiver (FEC_RX.grc)**

| **Block**                              | **What it does**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|:---------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Source to Costas Loop                  | Unchanged from qpsk_Rx.grc: offset tuning, channel filter, AGC, FLL Band-Edge, Polyphase Clock Sync and a Costas loop of order 4, giving one corrected sample per symbol.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Coded Frame Receiver (Embedded Python) | Finds frames and their carrier phase with Equation (21.4), reads the mode word, turns the coded symbols into LLRs (I and Q), and decodes them with the decoder of the code, many frames at a time (every second, or as soon as 128 frames wait). Checks the CRC-32, rebuilds and saves the text file, counts the bit errors after decoding (against ref_file or the CRC-checked copy) and before decoding (hard decisions of the channel bits of frames that pass their CRC, compared with the re-encoded bits), and estimates *E*~b~/*N*~0~. If the computer cannot decode as fast as frames arrive, it skips the oldest frames and says so in the status line. |
| Number Sink                            | BER after decoding (since start and last 100 frames), frames received, frames with a CRC error, text file received, BER before decoding, and the *E*~b~/*N*~0~ estimate.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Status line                            | The code and rate in use, the error rates, *E*~b~/*N*~0~ and the latest text.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |

## Procedure

To see the codes at work, the link must be weak enough to make errors without coding. Use a cable with enough attenuation, or antennas far apart, and adjust the TX VGA gain so that the uncoded link has a BER of about 10^−2^.

### Part A: Start the link without coding

1.  Run `FEC_TX.grc` with **Channel code** set to *No coding*, at 866 MHz. Run `FEC_RX.grc` and lock it as in [Experiment 18](exp18-qpsk-link-synchronisation-and-ber-measurement.md) (four steady clusters).

2.  Lower the TX VGA gain until the BER is about 10^−2^ and the *E*~b~/*N*~0~ estimate is about 4–5 dB. Most frames now fail their CRC and the text file stops growing. Note this setting: it is the reference for Part B.

### Part B: The four codes at rate 1/2

1.  Without changing the gain, set the code rate to 1/2 and the channel code to *Convolutional*. The receiver follows by itself (the status line shows the code). Press Reset BER, wait 20 s and record in Table 21.5 the BER before and after decoding, the frames with a CRC error, the text file received and the *E*~b~/*N*~0~ estimate.

2.  Repeat with *Turbo*, *Polar* and *LDPC*.

3.  Explain why the BER before decoding is higher with coding than without, at the same transmit gain (Equation 21.1).

**Table 21.5: The four codes at rate 1/2 and the same transmit gain**

| **Code**      | ***E*~b~/*N*~0~ (dB)** | **BER before** | **BER after** | **CRC errors (%)** | **File received?** |
|:--------------|:-----------------------|:---------------|:--------------|:-------------------|:-------------------|
| None          |                        |                |               |                    |                    |
| Convolutional |                        |                |               |                    |                    |
| Turbo         |                        |                |               |                    |                    |
| Polar         |                        |                |               |                    |                    |
| LDPC          |                        |                |               |                    |                    |

### Part C: Coding gain

1.  For each code at rate 1/2, and without coding, lower the TX VGA gain in 1 dB steps until more than 10 % of the frames fail their CRC. Record the *E*~b~/*N*~0~ estimate at the last gain where fewer than 10 % fail in Table 20.6. (For a better estimate, use smaller steps near the threshold.)

2.  The coding gain of each code is the difference from the uncoded value. Compare your values with Table 21.2 and Figure 20.2. How far is each code from the Shannon limit of 0 dB?

**Table 21.6: *E*~b~/*N*~0~ needed for a frame error rate below 10 %**

| **Code**      | **Rate 1/3** | **Rate 1/2** | **Rate 2/3** | **Rate 3/4** | **Gain at 1/2 (dB)** | **Text rate at 1/2** |
|:--------------|:-------------|:-------------|:-------------|:-------------|:---------------------|:---------------------|
| None          | —            | —            | —            | —            | —                    |                      |
| Convolutional |              |              |              |              |                      |                      |
| Turbo         |              |              |              |              |                      |                      |
| Polar         |              |              |              |              |                      |                      |
| LDPC          |              |              |              |              |                      |                      |

### Part D: Code rate

1.  Choose one family (for example LDPC) and repeat Part C for rates 1/3, 2/3 and 3/4, completing its row of Table 20.6. Repeat for the other families if time allows.

2.  Plot the *E*~b~/*N*~0~ needed against the rate for each family, together with the Shannon limit of Equation (21.2). How does the gap to the limit change with the rate?

### Part E: The best code for the link

1.  At three signal levels (strong, medium and weak, set with the TX VGA gain), find the combination of code and rate that delivers the text file with the highest text rate (Table 21.2) while fewer than 10 % of frames fail.

2.  This is **adaptive coding**: LTE, 5G and Wi-Fi choose the code rate (and the modulation, [Experiment 20](exp20-higher-order-qam-16-to-256-qam.md)) for every transmission from the measured signal quality.

### Part F: The cost of decoding

1.  With a strong signal, run each code at rate 1/2 and watch the processor load of the receiver (for example with `top` in a terminal). Lower the signal until frames begin to fail and watch again.

2.  Which decoder uses the most processing, and why does its load grow when the signal is weak? Does the status line ever report skipped frames?

## Conclusion

A channel code trades bit rate for robustness: with rate *R*, the link carries *R* times the bit rate but works at an *E*~b~/*N*~0~ 6–8 dB lower than uncoded QPSK. Soft-decision decoding and coherent detection, with the carrier phase taken from the access code of each frame, let the decoders use all the information in the received symbols. Turbo and LDPC codes come within about 2 dB of the Shannon limit even with blocks of only 512 bits; polar codes with successive cancellation and convolutional codes are simpler but about 1–2 dB worse. Puncturing and shortening give each code a range of rates, and choosing the rate from the signal quality is what modern radios do continuously.
