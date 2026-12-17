# Experiment 2: Custom Signal-Processing Blocks in Python

!!! info "From the book"
    Part II, Introduction to YESDR Studio. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To create a custom signal processing block in Python using the Embedded Python Block in YESDR Studio, and to use it to add or multiply two signals.

**Software:** YESDR Studio. The finished flowgraph is provided as `embeddedPythonBlock.grc`.

## Overview

The Embedded Python Block lets you write your own processing block directly inside a flowgraph, without building a separate out-of-tree module. Its parameters, ports and name come from the Python code, so changing the code and saving it changes the block in YESDR Studio.

In this experiment one block performs two different operations, selected by a parameter. This shows how a custom block can be controlled from the YESDR Studio properties window.

## Procedure

### Step 1: Build the flowgraph

1.  Open YESDR Studio and create a new flowgraph.

2.  Set the **samp_rate** variable to `32000` (32k).

3.  Add two **Signal Source** blocks and set each to: Output Type **Complex**, Waveform **Cosine**, Frequency `1000` (1k), Amplitude `1`, Offset `0`, Initial Phase `0`, Sample Rate `samp_rate`.

4.  Add two **Multiply Const** blocks (type **Complex**). Set the constant to `0.5` for the first source and `1` for the second.

5.  Add a **QT GUI Sink** (type **Complex**) with FFT Size `1024`, Center Frequency `0` and Bandwidth `samp_rate`.

### Step 2: Add the Embedded Python Block

1.  Press **Ctrl+F**, type `Python Block` and double-click **Python Block** (the Embedded Python Block) to add it to the flowgraph.

2.  Double-click the block to open its properties and click **Open in Editor**. If asked, choose a text editor.

3.  Replace the example code with the code shown in the listing below.

4.  Save the file in the editor. YESDR Studio reads the code and updates the block. The block is now named **Add or Multiply Block**, with two inputs, one output and an **Additionflag** parameter.

    ```python
    import numpy as np
    from gnuradio import gr

    class blk(gr.sync_block):
        def __init__(self, additionFlag=True):
            gr.sync_block.__init__(
                self,
                name='Add or Multiply Block',
                in_sig=[np.complex64, np.complex64],
                out_sig=[np.complex64]
            )
            self.additionFlag = additionFlag

        def work(self, input_items, output_items):
            if self.additionFlag:
                output_items[0][:] = input_items[0][:] + input_items[1][:]
            else:
                output_items[0][:] = input_items[0][:] * input_items[1][:]
            return len(output_items[0])
    ```

### Step 3: Connect the blocks

1.  Connect the first Signal Source to the first Multiply Const, and the second Signal Source to the second Multiply Const.

2.  Connect the first Multiply Const to input **0** and the second Multiply Const to input **1** of the Add or Multiply Block.

3.  Connect the output of the Add or Multiply Block to the QT GUI Sink.

![Flowgraph using the Embedded Python Block](images/exp02-fig1.webp)

*Figure 2.1: Flowgraph using the Embedded Python Block*

### Step 4: Run and observe

1.  Click **Run** (or press **F6**). The QT GUI Sink window opens.

2.  With **Additionflag** set to `True`, the two signals are added. Observe the spectrum, time and constellation plots.

3.  Stop the flowgraph, double-click the Add or Multiply Block and set **Additionflag** to `False`.

4.  Run the flowgraph again. The two signals are now multiplied. Compare the plots with the previous run. **Expected result:** With addition, the output is a single 1 kHz tone with amplitude 1.5 (0.5 + 1). With multiplication, the two 1 kHz complex tones multiply to give a single 2 kHz tone with amplitude 0.5 (0.5 × 1), because the frequencies add. Check these against what you see in the plots.
