# Experiment 34: Modulation Classification using CNN

## Aim

To identify the modulation type of received signals using a Convolutional Neural Network (CNN), covering dataset preparation, model training, evaluation and prediction. Four methods are given: Method 1 uses the Deep Radio<sup>®</sup> and Wi-Guy hardware, Method 2 uses the Kaggle platform with real-time samples, Method 3 runs the whole workflow in real time in Deep Radio<sup>®</sup> Forge, and Method 4 uses simulated signals on Kaggle with no hardware.

## Description

This experiment trains a CNN to recognise the modulation type of a signal from captured IQ samples. Samples of each modulation class (for example BPSK, QPSK and GMSK) are captured from signals transmitted by the Deep Radio<sup>®</sup> and saved as `.npy` files, split into training and testing sets. The CNN is trained on the training set, evaluated on the testing set using accuracy, a classification report and a confusion matrix, and then used to predict the modulation type of live signals.

The same workflow can be run in the cloud on Kaggle using the RFSC dataset, with extra notebooks to inspect the feature maps and the learned weights and biases of the network.

The chapter first gives the theory: what modulation classification is, the modulation schemes the Deep Radio<sup>®</sup> transmits, how received IQ samples are turned into an input the network can learn from, and how a CNN is trained and evaluated. It then describes the Deep Radio<sup>®</sup> system model, the dataset and the CNN architecture, followed by the four methods, the results, and a walkthrough of the analysis notebooks.

## Hardware and software

-   **Deep Radio<sup>®</sup>:** the transceiver that generates and transmits the modulated waveforms. It can transmit and receive from 50 MHz to 6 GHz. The supplied telescopic antenna suits 75 MHz to 1 GHz, which covers the 810 MHz test carrier and the GSM-900 band. The waveforms are built in Deep Radio<sup>®</sup> Forge.

-   **Deep Radio<sup>®</sup> Forge:** a toolkit of signal-processing blocks for building software radios. It runs with real RF hardware or as a pure simulation. Flowgraphs are built graphically in Deep Radio<sup>®</sup> Forge, and the Osmocom Sink block sets the transmit frequency, gain and bandwidth.

-   **Wi-Guy:** the SDR-based receiver kit. It converts the radio signal captured by its antenna into discrete-time baseband IQ samples, and its computing unit stores the samples and runs the Python scripts for dataset collection, training, testing and prediction.

**Python libraries used**

| **Library**         | **Purpose**                                                                                |
|:--------------------|:-------------------------------------------------------------------------------------------|
| NumPy               | Arrays, linear algebra, Fourier transforms and matrices                                    |
| time                | Time-related functions                                                                     |
| scipy.signal        | Filtering functions, filter design tools and interpolation                                 |
| scikit-learn        | Data preprocessing, model selection and evaluation (for example the classification report) |
| pandas              | Analysing, cleaning and manipulating data                                                  |
| pickle              | Saving Python objects (such as the training history) to a file                             |
| matplotlib / pyplot | Plots of signals, loss and accuracy                                                        |
| seaborn             | Statistical graphics, such as the confusion-matrix heat map                                |

## Dataset preparation

For each modulation class, 500 captures are recorded at 810 MHz and split 75:25 into training and testing sets:

**Samples collected for each modulation type**

| **Class** | **Frequency** | **Total captures** | **Training** | **Testing** |
|:----------|:--------------|:-------------------|:-------------|:------------|
| BPSK      | MHz           |                    |              |             |
| QPSK      | MHz           |                    |              |             |
| GMSK      | MHz           |                    |              |             |

The receiver captures the training and testing data with the command below. When prompted, enter the class name that matches the waveform the Deep Radio<sup>®</sup> is transmitting. The captures are saved as `.npy` files and can be copied to a PC with an SFTP client such as FileZilla.

```bash
$ sudo python3 prepare_data_deep-radio_train_and_test.py -decimation_rate 12 -sampling_rate 2400000 -sdr 1
```

## Method 1: Using Deep Radio<sup>®</sup> and Wi-Guy

**Required hardware:** Deep Radio<sup>®</sup>, Wi-Guy

**Required software:** Python

### I. Dataset Preparation

1.  Switch on the Deep Radio<sup>®</sup> and Wi-Guy.

2.  Open the Deep Radio<sup>®</sup> Forge window.

3.  Open and run the BPSK modulation flowgraph from the directory `Desktop/ML`.

4.  Check the status of the waveform transmission at the bottom left of the screen.

5.  On the Wi-Guy, go to the `CNN` directory.

6.  Run the following command:

    ```bash
    $ sudo python3 prepare_data_deep-radio_train_and_test.py -sampling_rate 2400000 -decimation_rate 12 -sdr 1
    ```

7.  When prompted **Enter class name:**, enter `BPSK`. The BPSK samples are captured and saved in `.npy` format. Collection ends when the number of testing samples set in the code is reached. The program then asks for a class name again.

8.  In the Deep Radio<sup>®</sup> Forge window, stop the BPSK transmission. Open and run the QPSK modulation flowgraph from `Desktop/ML`.

9.  On the Wi-Guy, enter `QPSK` as the class name.

10. Repeat for the other modulation types.

11. Two folders, `training_data` and `testing_data`, are created. Each contains a sub-folder for every modulation class (BPSK, QPSK, GMSK, etc.).

12. Each sub-folder of `training_data` holds 375 `.npy` files and each sub-folder of `testing_data` holds 125.

### II. Model Generation

1.  On the Wi-Guy, go to the `CNN` directory.

2.  Run the following command:

    ```bash
    $ sudo nano train_data_deep-radio.py
    ```

3.  In the code, set the path to the `training_data` folder in the `train_path` line and the order of the modulation types in the `classes` line. Enter the CNN model name and the history name in the lines provided.

4.  Run the following command:

    ```bash
    $ sudo python3 train_data_deep-radio.py
    ```

5.  The CNN model and its history are generated and saved on the Wi-Guy.

### III. Model Evaluation

1.  On the Wi-Guy, go to the `CNN` directory.

2.  Run the following command:

    ```bash
    $ sudo nano test_data_deep-radio.py
    ```

3.  In the code, set the path to the `testing_data` folder in the `test_path` line and the order of the modulation types in the `classes` line. Enter the paths to the generated CNN model and history in the lines provided.

4.  Run the following command:

    ```bash
    $ sudo python3 test_data_deep-radio.py
    ```

5.  The test accuracy and classification report are displayed. The loss vs epochs, accuracy vs epochs and confusion matrix plots are saved on the Wi-Guy.

### IV. Model Prediction

1.  Switch on the Deep Radio<sup>®</sup> and open the Deep Radio<sup>®</sup> Forge window.

2.  Open and run the BPSK modulation flowgraph from `Desktop/ML`.

3.  Check the status of the waveform transmission at the bottom left of the screen.

4.  Switch on the Wi-Guy and go to the `CNN` directory.

5.  Run the following command:

    ```bash
    $ sudo nano predict_deep-radio.py
    ```

6.  In the code, set the path to the generated CNN model and the order of the modulation types in the `classes` line.

7.  Run the following command:

    ```bash
    $ sudo python3 predict_deep-radio.py
    ```

8.  The predicted class and the prediction accuracy are displayed.

9.  Stop the BPSK transmission on the Deep Radio<sup>®</sup> and run the flowgraph of another modulation type (for example QPSK). Check the new prediction on the Wi-Guy.

## Method 2: Using the Kaggle Platform (Real-Time Samples)

### Kaggle account and files

-   Go to www.kaggle.com, click **Register** and create an account.

-   Download the Python files and notebooks from: https://tinyurl.com/crl-comsnets

-   The dataset (RFSC dataset) is at: https://www.kaggle.com/datasets/chandharlabs/rfsc-dataset

### A. Training

1.  Go to the **Code** menu on the left side and click **New Notebook**.

2.  From the **File** menu, use the upload option to upload `train_CNN_NITT_2023.ipynb`.

3.  Enter a name for the notebook in the header.

4.  Click **Add data** in the top right corner. Using the **search by URL** tab and the RFSC dataset link above, add the training and testing data to the notebook.

5.  In the "Data for training the model" cell, set the `train_path` line to:

    ```text
    /kaggle/input/rfsc-dataset/Dataset_Deep_Radio/Dataset_Deep_Radio/training_data
    ```

6.  In the `model.save` line, enter the model name with the `.hdf5` extension.

7.  Run the notebook. Use **Run current cell** for one cell, or **Run all** for the whole notebook. The output of each cell is shown after it runs.

8.  To keep the results, click **Save Version**. In the window that opens, select **Save & Run All (Commit)**. Under **Advanced settings** (bottom left), select **Always save output when creating a Quick Save**.

9.  The CNN model and its output graphs are saved in that version.

10. To download them, open the version with **Go to viewer**, click the **Data** menu and open **Output** on the right. Click the three vertical dots and download the output. A results folder in `.zip` format is saved to your Downloads folder.

### B. Testing

1.  Click **New Notebook** and upload `test_CNN_NITT_2023.ipynb`.

2.  Upload the results `.zip` folder downloaded from the training notebook.

3.  Give the paths of the model file and the history file from the results folder.

4.  In the "Call the CNN Model for testing" cell, set the `test_path` line to:

    ```text
    /kaggle/input/rfsc-dataset/Dataset_Deep_Radio/Dataset_Deep_Radio/testing_data
    ```

5.  Click **Run all**. The model is evaluated on the RFSC testing data, and the loss vs epochs, accuracy vs epochs and confusion matrix plots and the metrics are displayed.

### E. Prediction

The sample used for prediction was captured with the receiver SDR on the Wi-Guy using this command:

```bash
$ rx_sdr -f 810000000 -g 40 -s 2400000 -n 1221376 BPSK_1.dat
```

1.  Click **New Notebook** and upload `predict_cnn.ipynb`.

2.  Upload the results `.zip` folder from the training notebook.

3.  Give the path of the model file from the results folder.

4.  In the "Predicting the modulation type used in the real-time signals" cell, set the `filename` line to the path of a single sample file, for example:

    ```text
    /kaggle/input/rfsc-dataset/Dataset_Deep_Radio/Dataset_Deep_Radio/Samples_for_Prediction/dat format/BPSK_1.dat
    ```

5.  In the same cell, set the `path` line to the sample folder:

    ```text
    /kaggle/input/rfsc-dataset/Dataset_Deep_Radio/Dataset_Deep_Radio/Samples_for_Prediction/dat format
    ```

6.  Run the notebook. The model prediction results are displayed.

## Method 3: Using Deep Radio<sup>®</sup> Forge (Real Time)

In this method the whole workflow runs inside Deep Radio<sup>®</sup> Forge. Custom **Embedded Python Blocks** (see [Experiment 1](exp01-using-the-embedded-python-block-in-deep-radio-forge.md)) read the receiver SDR, build the dataset, train the CNN and classify live signals. Four flowgraphs are used, one for each stage:

**Flowgraphs used in Method 3**

| **Stage**                 | **Flowgraph**                                | **Embedded blocks**                              | **Result**                                      |
|:--------------------------|:---------------------------------------------|:-------------------------------------------------|:------------------------------------------------|
| I. Collect the dataset    | `embeddedPythonBlockDeepRadioSource.grc`     | Deep Radio<sup>®</sup> Source → Deep Radio<sup>®</sup> Dataset Collector | Training and testing `.npy` files for one class |
| II\. Check a capture      | `embeddedPythonBlockDeepRadioProcessing.grc` | File Source → Throttle → Deep Radio<sup>®</sup> IQ Display   | Plots of the I/Q samples and the 28 × 28 images |
| III\. Train the CNN       | `embeddedPythonBlockDeepRadioTrain.grc`      | Deep Radio<sup>®</sup> CNN Trainer                           | Trained model, plots, report and settings       |
| IV\. Predict in real time | `embeddedPythonBlockDeepRadioPrediction.grc` | Deep Radio<sup>®</sup> Source → Deep Radio<sup>®</sup> CNN Predictor     | Live modulation class and confidence            |

**Required hardware:** Deep Radio<sup>®</sup> (transmitter) and the Deep Radio<sup>®</sup> Receiver

**Required software:** Deep Radio<sup>®</sup> Forge, Python with an SDR library (such as `SoapySDR`), SciPy, TensorFlow/Keras, scikit-learn and Matplotlib

### I. Dataset collection

1.  On the Deep Radio<sup>®</sup>, open and run the BPSK flowgraph from `Desktop/ML` (as in Method 1), so that BPSK is transmitted at 810 MHz.

2.  On the receiver, open `embeddedPythonBlockDeepRadioSource.grc` in Deep Radio<sup>®</sup> Forge (Figure 34.11).

3.  Double-click **Deep Radio<sup>®</sup> Source** and check: **freq** 810000000, **sample_rate** 2400000, **gain** 40.

4.  Double-click **Deep Radio<sup>®</sup> Dataset Collector** and set the parameters in the table below. Set **classname** to the modulation being transmitted, for example `’BPSK’`.

5.  Run the flowgraph. The terminal shows the settings, then a message for every capture saved, for example `CAPTURE SAVED SUCCESSFULLY`, `Dataset: TRAIN` and `Capture: 12 / 500`. The frequency plot shows the received spectrum.

6.  When `DATASET COLLECTION COMPLETED` appears, close the window.

7.  On the Deep Radio<sup>®</sup>, stop BPSK and start the next modulation (for example QPSK). Change **classname** to match and run the flowgraph again. Repeat for every class.

**Deep Radio<sup>®</sup> Dataset Collector parameters**

| **Parameter**       | **Value to use**          | **Meaning**                                                                                   |
|:--------------------|:--------------------------|:----------------------------------------------------------------------------------------------|
| classname           | ’BPSK’, ’QPSK’, ’GMSK’, … | Class folder name; must match the transmitted modulation                                      |
| decimation_rate     | 12                        | Decimation factor D                                                                           |
| samples_per_capture | 600000                    | Input samples in one capture (0.25 s at 2.4 MS/s)                                             |
| num_captures        | 500                       | Captures to collect for this class (the flowgraph is saved with 10, for a quick test)         |
| train_ratio         | 0.75                      | Share of captures saved for training; the rest are for testing                                |
| output_dir          | ’/home/chandharlabs’      | Folder in which training_data and testing_data are created (saved as ’.’, the current folder) |
| max_failed_captures | 20                        | Stop after this many failed captures (saved as 1)                                             |

<figure markdown>
![Dataset collection flowgraph (embeddedPythonBlockDeepRadioSource.grc)](images/exp34-fig4.webp)
<figcaption>Figure 34.11: Dataset collection flowgraph (embeddedPythonBlockDeepRadioSource.grc)</figcaption>
</figure>

**How it works.** The **Deep Radio<sup>®</sup> Source** block controls the receiver SDR directly through its Python library. Like `read_samples_sdr()` in the training notebook, it tunes 250 kHz below the wanted frequency to keep the receiver SDR’s DC spike off the signal, then shifts the samples back with a software oscillator (NCO). The oscillator phase is carried from one read to the next, so the shift is continuous:

$$y[n] = x[n] \cdot  \exp ( -j 2π f_{\mathrm{offset}} n / f_{s} ),\qquad f_{\mathrm{offset}} = 250 \mathrm{kHz}$$

It reads 16,384 samples at a time and passes exactly as many as Deep Radio<sup>®</sup> Forge asks for, keeping the rest for the next call. The crystal error correction is set to 56 ppm; change it to suit your dongle.

The **Deep Radio<sup>®</sup> Dataset Collector** block collects 600,000 samples, checks them for invalid values (NaN or Inf), and decimates them by 12 with a zero-phase FIR anti-aliasing filter (`scipy.signal.decimate`), giving 50,000 samples. Before collection starts, it builds a shuffled list containing “train” 375 times and “test” 125 times (for 500 captures), so each capture is sent to `training_data/<class>` or `testing_data/<class>` at random in a 75:25 ratio. Each capture is saved as `samples-<random id>.npy`, read back to check it, and counted. When all captures are done, it ignores further samples until the flowgraph is closed.

### II. Checking a capture

1.  Open `embeddedPythonBlockDeepRadioProcessing.grc` (Figure 34.12).

2.  In the **File Source** block, set **File** to one of the saved `.npy` files, for example `/home/chandharlabs/training_data/BPSK/samples-7acd8ab4da234d83.npy`. Leave **Type** as **Byte** and **Repeat** as **No**.

3.  Run the flowgraph and close the window when the terminal shows `Visualization completed.`

4.  Open the `plots` folder shown in the terminal and look at the five plots.

<figure markdown>
![Capture-checking flowgraph (embeddedPythonBlockDeepRadioProcessing.grc)](images/exp34-fig5.webp)
<figcaption>Figure 34.12: Capture-checking flowgraph (embeddedPythonBlockDeepRadioProcessing.grc)</figcaption>
</figure>

**How it works.** The File Source reads the `.npy` file as raw bytes, and the **Throttle** block passes them at 1 million bytes per second. The **Deep Radio<sup>®</sup> IQ Display** block stores all the bytes. When the flowgraph stops, it rebuilds the NumPy array from them (`np.load` on the stored bytes), prints the minimum, maximum, mean and standard deviation of I and Q, and takes the first 28 × 28 = 784 samples. It saves five plots: the I waveform, the Q waveform, the interleaved IQ samples, and the I and Q channels of the 28 × 28 × 2 image (`I_waveform.png`, `Q_waveform.png`, `IQ_combined.png`, `I_image.png`, `Q_image.png`). These are the same views as Figures 34.7 to 34.9.

### III. Training the CNN

1.  Open `embeddedPythonBlockDeepRadioTrain.grc`. It contains a single block, **Deep Radio<sup>®</sup> CNN Trainer**, with no connections (Figure 34.13).

2.  Set its parameters: **training_dir** `"/home/chandharlabs/training_data"`, **testing_dir** `"/home/chandharlabs/testing_data"`, **output_dir** (for example `"/home/chandharlabs/modelfile"`), **epochs** 70 and **batch_size** 128.

3.  Run the flowgraph. Training runs in the background, and its progress (steps \[1\] to \[8\] and one line per epoch) is printed in the terminal.

4.  When `CNN TRAINING COMPLETED` and the test accuracy appear, close the window. (Closing it earlier waits until training has finished.)

<figure markdown>
![Training flowgraph (embeddedPythonBlockDeepRadioTrain.grc)](images/exp34-fig6.webp)
<figcaption>Figure 34.13: Training flowgraph (embeddedPythonBlockDeepRadioTrain.grc)</figcaption>
</figure>

**How it works.** The block trains in a separate thread, so the Deep Radio<sup>®</sup> Forge window stays responsive. Its steps are:

-   **Classes.** It uses the class folders found in *both* the training and testing directories, in alphabetical order (for example BPSK, GMSK, QPSK). At least two classes are needed.

-   **Loading.** From each `.npy` file it takes the first 784 complex samples, stacks I and Q, and reshapes them into 28 × 28 × 2, so channel 0 holds I and channel 1 holds Q. Files that are not complex, are too short or contain NaN/Inf values are skipped.

-   **Normalisation.** All samples are divided by the RMS value of the training data, *x*~RMS~ = √(mean(*x*^2^)), so the inputs have a similar scale whatever the receiver gain. The same value is applied to the test data.

-   **Validation split.** 20% of the training data is kept for validation, with the same class mix (stratified split).

-   **Model.** The CNN is the one described in the CNN architecture section: three 3 × 3 convolution layers (128, 64, 64 filters) with max pooling, a 128-neuron dense layer and a softmax output with one neuron per class. It is trained with Adam and categorical cross-entropy.

-   **Stopping early.** Training stops if the validation loss has not improved for 10 epochs, and the best weights are restored. The model with the best validation accuracy is also saved during training.

-   **Evaluation.** The model is tested on the testing data, and a classification report and a confusion matrix are produced.

**Files saved by the trainer in output_dir**

| **File**                                          | **Contents**                                                                                |
|:--------------------------------------------------|:--------------------------------------------------------------------------------------------|
| `DeepRadio_CNN.keras`                             | Model with the best validation accuracy                                                     |
| `DeepRadio_CNN_Final.keras`                       | Model at the end of training (best weights restored)                                        |
| `classification_report.txt`                       | Precision, recall and F1 score per class, test loss and test accuracy                       |
| `ConfusionMatrix.png`, `Accuracy.png`, `Loss.png` | Confusion matrix and training curves                                                        |
| `class_mapping.json`                              | Class number → class name                                                                   |
| `configuration.json`                              | Classes, input shape, epochs, batch size, normalisation RMS, test results and sample counts |

### IV. Real-time prediction

1.  Transmit a modulated signal from the Deep Radio<sup>®</sup>, or choose a live signal (for example a GSM carrier).

2.  Open `embeddedPythonBlockDeepRadioPrediction.grc` (Figure 34.14). Set **freq** in the **Deep Radio<sup>®</sup> Source** block to the signal’s frequency (810 MHz for the Deep Radio<sup>®</sup> test signals).

3.  Copy the trained model to the path the predictor loads, `/home/chandharlabs/Downloads/cnnmodel.keras`, or change **Model_Path** in the block’s code.

4.  Run the flowgraph. Every 600,000 samples (0.25 s), the terminal prints the prediction number, the modulation, the confidence and the probability of every class.

<figure markdown>
![Real-time prediction flowgraph (embeddedPythonBlockDeepRadioPrediction.grc)](images/exp34-fig7.webp)
<figcaption>Figure 34.14: Real-time prediction flowgraph (embeddedPythonBlockDeepRadioPrediction.grc)</figcaption>
</figure>

**How it works.** The **Deep Radio<sup>®</sup> CNN Predictor** block collects 600,000 samples, checks them, and puts them in a queue. A separate prediction thread takes each capture, decimates it by 12, interleaves I and Q, keeps the first 1,568 values, reshapes them into 28 × 28 × 2, and runs the CNN. The class with the highest softmax probability is reported. If predictions fall behind, up to 10 captures wait in the queue; further captures are dropped and counted.

Example of the output (your values will differ):

```text
====================================
Prediction: 4
Frequency: 940.6 MHz
Modulation: GMSK
Confidence: 99.2 %
Class probabilities:
16QAM : 0.0100%
...
```

## Method 4: Simulation-based Classification on Kaggle (No Hardware)

The classifier can also be trained and tested on simulated signals, with no hardware, using the Kaggle notebook `prepare_train_test_predict_OFDM_simulation.ipynb`. The notebook has four modes, selected in the *define functions, mode, parameter* cell and in the execution-mode cell.

### A. Dataset generation

1.  In the *define functions, mode, parameter* cell, set the mode to `prepare` and enter the SNR (dB).

2.  In the *Main code to prepare, train, test, and predict* cell, enter the class names and the number of training and testing signals.

3.  Select `prepare` as the execution mode.

4.  Click **Save Version**. Download the dataset from the output of the saved version.

### B. Training

1.  Upload the generated dataset into the same notebook.

2.  Set the mode to `train` and enter the DIM1, DIM2 and DIM3 values (the input dimensions).

3.  In the main code cell, paste the training dataset path into the train path line.

4.  Select `train` as the execution mode and click **Save Version**. Download the generated model from the output of the saved version.

### C. Testing

1.  Upload the generated model into the same notebook.

2.  Set the mode to `test`, paste the testing dataset path into the test path line, and enter the paths of the model and its history.

3.  Select `test` as the execution mode and run the notebook. The loss vs epoch and accuracy vs epoch plots and the confusion matrix are displayed.

### D. Prediction

1.  Set the mode to `predict`.

2.  Paste the prediction dataset path into the test path line, and enter the paths of the model and its history.

3.  Give the path of the prediction samples, select `predict` as the execution mode and run the notebook. The prediction results are displayed.

## Online prediction of live GSM signals

The trained model can classify real signals from nearby cellular base stations. GSM uses GMSK modulation, so a correctly trained model should predict GMSK for live GSM-900 channels. This is a useful check that the model works on signals it was never trained on.

1.  From the PC, connect to the Wi-Guy:

    ```bash
    $ ssh wi-guy@10.0.0.10
    ```

2.  Scan the GSM-900 band for active base-station channels with kalibrate (`kal`). It lists each channel number, its frequency and its received power.

    ```bash
    $ kal -s GSM900
    ```

3.  Run the prediction script:

    ```bash
    $ sudo python3 predict_deep-radio.py
    ```

4.  The script prints each channel frequency (in MHz), the predicted class and the confidence (%), for example:

    ```text
    940.4  GMSK  99.36
    940.6  GMSK  90.486
    ```

## Summary

Modulation classification identifies how a signal was modulated from its IQ samples alone. With Deep Radio<sup>®</sup>, BPSK, QPSK and GMSK waveforms are transmitted at 810 MHz, and the received samples are decimated and reshaped into 28 × 28 × 2 images. A CNN with three convolution layers and 244,739 parameters then classifies them. At test position 1 it reached 99.5% accuracy, and it also recognises the GMSK modulation of live GSM base stations.
