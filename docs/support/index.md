---
title: Support
---

# Support

Help with setting up Deep Radio<sup>®</sup>, running the experiments and getting the right edition for your lab.

<div class="bw-grid bw-grid--talks" markdown>

<a class="bw-card" href="mailto:info@basigwireless.com?subject=Deep%20Radio%20technical%20support"><span class="bw-card__icon">:material-tools:</span><strong>Technical support</strong><span class="bw-card__desc">Problems with the hardware, software, flowgraphs or experiments.</span><span class="bw-card__more">info@basigwireless.com :material-arrow-right:</span></a>

<a class="bw-card" href="mailto:sales@basigwireless.com?subject=Deep%20Radio%20enquiry"><span class="bw-card__icon">:material-handshake-outline:</span><strong>Sales and demos</strong><span class="bw-card__desc">Pricing, quotations, editions, upgrades and product demos.</span><span class="bw-card__more">sales@basigwireless.com :material-arrow-right:</span></a>

</div>

## Before you write to us

Include these details so we can help on the first reply:

- [x] Your **edition**: Deep Radio<sup>®</sup> or Deep Radio<sup>®</sup> Pro ([how to tell them apart](../getting-started/editions.md))
- [x] The **experiment number** and the step where the problem started
- [x] Whether you are working **over the air** (antennas) or **cabled** (cable and attenuator)
- [x] The **centre frequency**, **sample rate** and **gain** settings you used
- [x] A **screenshot** of the window and any **error text from the terminal**, copied as text

## Troubleshooting

### The receiver shows no signal

1. Check that **both** flowgraphs are running: the transmitter on one station and the receiver on the other.
2. Set the transmitter and receiver to the **same centre frequency**.
3. Check that the antennas, or the cable and attenuator, are firmly connected to both radio units.
4. If the receiver station is a standard Deep Radio<sup>®</sup>, check that the frequency is no higher than **1.76 GHz**.
5. Raise the receive gain step by step, watching for clipping.

### Nothing is received above 1.76 GHz, or the receiver station cannot transmit

On the standard **Deep Radio<sup>®</sup>**, the receiver station is receive-only and covers 50 MHz – 1.76 GHz. To receive higher bands (for example, Wi-Fi or higher cellular bands), use the transmitter station, which receives up to 6 GHz, or use **Deep Radio<sup>®</sup> Pro**. On Pro, both stations transmit and receive over 50 MHz – 6 GHz. See [Editions](../getting-started/editions.md).

### A wideband signal is cut off at the edges

The receive sampling rate sets how much spectrum you see at once. The receiver station on the standard **Deep Radio<sup>®</sup>** samples at up to 2.4 MS/s, so it captures roughly 2.4 MHz at a time. On **Deep Radio<sup>®</sup> Pro** it samples at up to 20 MS/s.

### The signal is distorted, clipped or the constellation is smeared

The signal is probably too strong. Lower the **transmit gain** first, then the **receive gain**, until the spectrum and constellation look clean. With a cabled setup, add attenuation between the two units.

### A flowgraph does not run or shows a sink error

- Open the `.grc` file named in the experiment with **YESDR Studio**. Where the experiment says to run a Python script instead, run it from a terminal in that folder, for example `python3 qpskGui.py`.
- Where an experiment offers several output (sink) blocks, enable **only one sink** at a time, as noted in [Experiment 17](../experiments/exp17-qpsk-link-synchronisation-and-ber-measurement.md).
- After changing a block, save the flowgraph and run it again.

### YESDR Studio does not open

YESDR Studio is already installed on the Deep Radio<sup>®</sup> units. Start it from the applications menu, or open a terminal and run:

```bash
yesdr-studio
```

If the terminal reports that the command is not found, or the window does not appear, contact technical support and include the terminal output. To install YESDR Studio on another PC running Ubuntu 22.04, follow the steps in the book's *The Lab Software: YESDR Studio* section.

### A machine-learning notebook cannot find the model or data

- Copy the paths of the **model file** and, where asked, the **history file** from the results folder into the notebook.
- In the code, check that `train_path` and `test_path` point to the `training_data` and `testing_data` folders.
- Check that the order of the modulation types in the `classes` line matches the sub-folders.

See [Experiment 44](../experiments/exp44-modulation-classification-with-deep-learning-cnn.md) for the full procedure.

## Frequently asked questions

??? question "Which experiment should I start with?"
    Start with [Experiment 1: Your First Flowgraph](../experiments/exp01-your-first-flowgraph-from-a-test-tone-to-a-live-fm-band.md). The full list is on the [Experiments](../experiments/index.md) page.

??? question "What is the difference between Deep Radio<sup>®</sup> and Deep Radio<sup>®</sup> Pro?"
    In both editions the transmitter station transmits and receives over 50 MHz – 6 GHz. The difference is the receiver station: on Deep Radio<sup>®</sup> it is receive-only, 50 MHz – 1.76 GHz, at up to 2.4 MS/s; on Deep Radio<sup>®</sup> Pro it transmits and receives over 50 MHz – 6 GHz at up to 20 MS/s. Pro also has more memory (16 GB RAM per station instead of 8 GB). See [Editions](../getting-started/editions.md).

??? question "Which frequency should I transmit on?"
    Only in a band and at a power level your national regulator and institution allow. In India, for example, the licence-exempt sub-GHz band is 865–867 MHz, so the 915 MHz default in some flowgraphs may need changing. Keep the transmit gain low and use a cable and attenuator where you can.

??? question "Can we run the jamming experiments over the air?"
    No. Operating a jammer is generally prohibited except by authorised agencies. Run jamming experiments only with cabled connections and attenuators, or inside a shielded enclosure.

??? question "How do I buy Deep Radio<sup>®</sup> or arrange a demo?"
    Email **[sales@basigwireless.com](mailto:sales@basigwireless.com)** and mention *Deep Radio<sup>®</sup>*. Product overview: [basigwireless.com/products/deep-radio](https://basigwireless.com/products/deep-radio/).
