# YESDR Studio

All the flowgraph experiments are built and run in **YESDR Studio** (*Your Extensible Software-Defined Radio*, pronounced *yes-dee-ar*), the software of the Deep Radio lab from BaSig Wireless Laboratories. It is a drag-and-drop studio for designing, running and studying software radios. You take blocks from a library, join them into a **flowgraph** on the canvas, and run it live on the Deep Radio Transmitter and Receiver. Flowgraphs are saved as `.grc` files.

YESDR Studio version 2.0.0 runs on Ubuntu 22.04. In Python code its package is imported as `gnuradio` (for example `from gnuradio import gr` in [Experiment 1](../experiments/exp01-using-the-embedded-python-block-in-yesdr-studio.md)), so standard flowgraph files and Python blocks work unchanged. YESDR Studio adds its own editor, the Deep Radio blocks and the lab experiments. It was previously called Deep Radio Forge, and it is free software released under the GNU General Public License v3.

<figure markdown>
![The YESDR Studio editor](images/yesdr-studio-editor.webp)
<figcaption>The YESDR Studio editor: the Explorer panel (left), a flowgraph on the canvas (centre) and the block library with the Deep Radio category at the top (right)</figcaption>
</figure>

## Main features

- **Explorer panel:** the lab folder as a file tree on the left. Double-click a flowgraph to open it; right-click to create, rename or delete files and folders.
- **Deep Radio menu:** *Open Experiment…* (Ctrl+Shift+O) opens the lab flowgraphs installed with YESDR Studio, and *Documentation* and *Support* link to this site.
- **Deep Radio blocks:** a **Deep Radio** category at the top of the block library holds the lab's own blocks (see below).
- **Your own blocks:** the `yesdr-make-block` command turns an Embedded Python Block ([Experiment 1](../experiments/exp01-using-the-embedded-python-block-in-yesdr-studio.md)) from any flowgraph into a permanent library block.

## Deep Radio blocks

| Block | What it does |
|---|---|
| **Deep Radio Receiver** (Deep Radio Source) | Receives with the receiver SDR. It tunes 250 kHz off-centre and shifts the signal back in software, so the DC spike never sits on the signal. It has a carrier-offset correction and an optional channel filter, and the frequency, gain and offset can be changed while it runs. |
| **Deep Radio Transmitter** (Deep Radio Sink) | Transmits with the transmitter SDR, with a *Transmit* on/off switch and IF gain and RF amplifier settings. Use whole-MHz sample rates, such as 2 MS/s. |
| **Deep Radio Lab Header** | A banner across the top of an experiment window that shows the experiment title. |

## Starting and updating

YESDR Studio is already installed on the Deep Radio units. Start it from the applications menu, or type `yesdr-studio` in a terminal.

To install it on another PC running Ubuntu 22.04, or to update it after a new release, use the scripts in its repository:

```bash
git clone https://github.com/basigwireless/yesdr-studio.git
cd yesdr-studio
./install_yesdr_studio.sh                 # first install: 30–90 minutes
git pull && ./update_yesdr_studio.sh      # later updates
```

The installer also installs the radio drivers, the Deep Radio blocks, the experiments and USB access for the radios. Log out and back in once when it finishes.
