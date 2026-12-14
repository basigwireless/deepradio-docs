# Experiment 25: Semantic (Analog) versus Digital Image Transmission

## Aim

To send the same picture over the same OFDM radio link in two ways, as ordinary digital data (bytes, CRC and QPSK) and as analog “semantic” values (the DCT of the picture placed directly on the subcarriers, with no bits), and to compare what the receiver shows as the channel gets worse or packets are lost.

## What you will learn

-   Why a digital link has a cliff, and why a link that sends analog values degrades gradually instead

-   How a picture is turned into analog values: YCbCr, a 2D discrete cosine transform (DCT), chunks, and a power allocation that follows the importance of each chunk

-   Why the transmit gain of a chunk should be proportional to λ\^(−1/4), where λ is the power of the chunk

-   How mixing packets with a Hadamard transform and reconstructing with an MMSE estimate makes a lost packet cost a little noise everywhere, not a hole

-   How the same OFDM packet carries digital or analog payloads, and how the header and the metadata are protected

-   How to read the receiver: the two image windows, the PSNR, the constellation of analog values, and the number of packets

**Hardware:** the Deep Radio<sup>®</sup> Transmitter and a receiving SDR (the Deep Radio<sup>®</sup> Source), with antennas or a cable and a 30–40 dB attenuator. **Software:** Deep Radio<sup>®</sup> Forge with the Deep Radio<sup>®</sup> blocks, the Python packages numpy and Pillow, and the two flowgraphs `SEM_TX.grc` and `SEM_RX.grc`. The OFDM numbers (64-point FFT, 16-sample prefix, 48 used subcarriers, 2 MS/s) are those of [Experiment 24](exp24-ofdm-text-transmission-and-reception.md), which should be done first; this experiment replaces the text message by a picture.

## Procedure

1.  Open both flowgraphs. Set both **Centre frequencies** to 866 MHz, a low **TX VGA gain**, and connect the radios by a cable with a 30–40 dB attenuator. In the transmitter set **What to send** to *Analog, then digital (compare)*, the **Maximum size** to 200 px, and leave the image file empty (the test pattern), or give the path of a picture of your own.

2.  Run the receiver, then the transmitter, and in the receiver box **Original image file for PSNR** type `test` (or the same path as at the transmitter) and press Enter. The transmitter window shows the picture that will be sent and the number of packets.

3.  Press **SEND IMAGE**. The analog window fills in within a fraction of a second, and the digital window fills in line by line, grey where bytes have not yet arrived, taking about four times as long. Read the packet counts, the SNR and the PSNR from the two status lines.

4.  Repeat with **Analog: DCT coefficients sent** set to 50 %, 25 % and 12.5 %. Note the number of packets and the PSNR, and compare the pictures. Which details are lost first?

5.  Set the fraction back to 100 % and raise the **Added noise amplitude** in steps. At each step press SEND IMAGE, and note the SNR that the receiver reports, the PSNR of the analog picture, and the number of digital packets that arrive. Find the SNR at which the digital picture first has missing parts, and the SNR at which the analog picture can no longer be decoded.

6.  Look at the constellation. For a digital packet you see four clusters; send a digital-only picture (mode 1) to see them. For an analog packet the 704 values form a cloud with a Gaussian-like spread (Figure 25.7 in the book). Explain why.

7.  With the noise at its lowest, lose packets on purpose, for example by briefly disconnecting the cable or covering the antenna during the burst, or by lowering the transmit gain during it. Compare the two pictures with Figure 25.10 in the book.

8.  Change the **Maximum size** to 100, 320 and 640 px and the **Colour** setting to Grayscale. Note how the number of packets, and so the air time, changes for the analog and the digital paths.

9.  Send the picture of your own, one with sharp text or fine texture and one that is smooth, and compare the packets needed and the PSNR for each at a given fraction.

## Conclusion

The same OFDM packet can carry bits or analog values. Bits give an exact copy if the SNR is above a threshold and a ruined picture below it. Analog values, in which the DCT of the picture is sent directly with a power that follows λ\^(−1/4), give a picture whose quality follows the SNR smoothly, with no threshold to choose, and which is little affected by lost packets because Hadamard mixing and an MMSE receiver turn a loss into noise. The price is that the result is never exact, that the metadata must get through, and that for a good channel a coding system with compression can do better. A link for pictures, video or sensor data, where a gradual loss of quality is acceptable and the channel varies, is a case for the analog path; a link for files is a case for the digital path.
