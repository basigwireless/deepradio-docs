# Experiment 47: Modulation Classification with Deep Learning (CNN)

!!! info "From the book"
    Part XIV, Machine Learning and Deep Learning. This page is the short form: the theory, results discussion, exercises and further reading are in **Deep Radio<sup>®</sup>: Hands-On Wireless AI**.

## Aim

To identify the modulation type of received signals using a Convolutional Neural Network (CNN), covering dataset preparation, model training, evaluation and prediction. Four methods are given: Method 1 uses the Deep Radio<sup>®</sup> and Wi-Guy hardware, Method 2 uses the Kaggle platform with real-time samples, Method 3 runs the whole workflow in real time in YESDR Studio, and Method 4 uses simulated signals on Kaggle with no hardware.

## Overview

This experiment trains a CNN to recognise the modulation type of a signal from captured IQ samples. Samples of each modulation class (for example BPSK, QPSK and GMSK) are captured from signals transmitted by the Deep Radio<sup>®</sup> and saved as `.npy` files, split into training and testing sets. The CNN is trained on the training set, evaluated on the testing set using accuracy, a classification report and a confusion matrix, and then used to predict the modulation type of live signals.

The same workflow can be run in the cloud on Kaggle using the RFSC dataset, with extra notebooks to inspect the feature maps and the learned weights and biases of the network.

The chapter first gives the theory: what modulation classification is, the modulation schemes the Deep Radio<sup>®</sup> transmits, how received IQ samples are turned into an input the network can learn from, and how a CNN is trained and evaluated. It then describes the Deep Radio<sup>®</sup> system model, the dataset and the CNN architecture, followed by the four methods, the results, and a walkthrough of the analysis notebooks.

## Hardware and software

-   **Deep Radio<sup>®</sup>:** the transceiver that generates and transmits the modulated waveforms. It can transmit and receive from 50 MHz to 6 GHz. The supplied telescopic antenna suits 75 MHz to 1 GHz, which covers the 810 MHz test carrier and the GSM-900 band. The waveforms are built in YESDR Studio.

-   **YESDR Studio:** a toolkit of signal-processing blocks for building software radios. It runs with real RF hardware or as a pure simulation. Flowgraphs are built graphically in YESDR Studio, and the Osmocom Sink block sets the transmit frequency, gain and bandwidth.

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

### Method 1: Using Deep Radio<sup>®</sup> and Wi-Guy

**Required hardware:** Deep Radio<sup>®</sup>, Wi-Guy

**Required software:** Python

#### I. Dataset Preparation

1.  Switch on the Deep Radio<sup>®</sup> and Wi-Guy.

2.  Open the YESDR Studio window.

3.  Open and run the BPSK modulation flowgraph from the directory `Desktop/ML`.

4.  Check the status of the waveform transmission at the bottom left of the screen.

5.  On the Wi-Guy, go to the `CNN` directory.

6.  Run the following command:

    ```bash
    $ sudo python3 prepare_data_deep-radio_train_and_test.py -sampling_rate 2400000 -decimation_rate 12 -sdr 1
    ```

7.  When prompted **Enter class name:**, enter `BPSK`. The BPSK samples are captured and saved in `.npy` format. Collection ends when the number of testing samples set in the code is reached. The program then asks for a class name again.

8.  In the YESDR Studio window, stop the BPSK transmission. Open and run the QPSK modulation flowgraph from `Desktop/ML`.

9.  On the Wi-Guy, enter `QPSK` as the class name.

10. Repeat for the other modulation types.

11. Two folders, `training_data` and `testing_data`, are created. Each contains a sub-folder for every modulation class (BPSK, QPSK, GMSK, etc.).

12. Each sub-folder of `training_data` holds 375 `.npy` files and each sub-folder of `testing_data` holds 125.

#### II. Model Generation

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

#### III. Model Evaluation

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

#### IV. Model Prediction

1.  Switch on the Deep Radio<sup>®</sup> and open the YESDR Studio window.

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

### Method 2: Using the Kaggle Platform (Real-Time Samples)

#### Kaggle account and files

-   Go to www.kaggle.com, click **Register** and create an account.

-   Download the Python files and notebooks from: https://tinyurl.com/crl-comsnets

-   The dataset (RFSC dataset) is at: https://www.kaggle.com/datasets/chandharlabs/rfsc-dataset

#### A. Training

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

#### B. Testing

1.  Click **New Notebook** and upload `test_CNN_NITT_2023.ipynb`.

2.  Upload the results `.zip` folder downloaded from the training notebook.

3.  Give the paths of the model file and the history file from the results folder.

4.  In the "Call the CNN Model for testing" cell, set the `test_path` line to:

    ```text
    /kaggle/input/rfsc-dataset/Dataset_Deep_Radio/Dataset_Deep_Radio/testing_data
    ```

5.  Click **Run all**. The model is evaluated on the RFSC testing data, and the loss vs epochs, accuracy vs epochs and confusion matrix plots and the metrics are displayed.

#### C. Feature maps

1.  Click **New Notebook** and upload `featuremap_CNN_NITT_2023.ipynb`.

2.  Upload the results `.zip` folder from the training notebook.

3.  Copy the paths of the model file and the history file from the results folder into the notebook.

4.  Run the notebook. It shows the filter outputs of the individual layers and the feature maps of the convolution and max-pooling layers.

#### D. Weights and biases

1.  Click **New Notebook** and upload `weight_bias_CNN_NITT_2023.ipynb`.

2.  Upload the results `.zip` folder from the training notebook.

3.  Copy the path of the model file from the results folder into the notebook.

4.  Run the notebook. It shows the weight and bias values of each layer.

#### E. Prediction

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

### Method 3: Using YESDR Studio Flowgraphs (Real Time)

In this method the whole workflow runs in YESDR Studio, with no separate scripts: a transmitter flowgraph sends the seven modulations, and four receiver flowgraphs collect the dataset, check it, train the CNN and classify live signals. A sixth flowgraph does the same without radios, with simulated signals. All six are in the `flowgraphs` folder of the course files. Each stage has its own **Embedded Python Block** (see [Experiment 2](exp02-custom-signal-processing-blocks-in-python.md)), whose code can be read and changed by double-clicking it.

**Flowgraphs used in Method 3**

| **Stage**                 | **Flowgraph**        | **Main blocks**                                                                           | **Result**                                                    |
|:--------------------------|:---------------------|:------------------------------------------------------------------------------------------|:--------------------------------------------------------------|
| Transmitter               | `MODCLS_TX.grc`      | Modulation Generator → Multiply Const → Deep Radio<sup>®</sup> Sink                                   | One of seven modulations at 50 kbaud                          |
| I. Collect the dataset    | `MODCLS_COLLECT.grc` | Deep Radio<sup>®</sup> Source → Frequency Xlating FIR Filter → Rational Resampler → Dataset Collector | Training and testing `.npy` files, one class at a time        |
| II\. Check a capture      | `MODCLS_CHECK.grc`   | Capture Viewer → Throttle → displays                                                      | The capture and its 28 × 28 × 2 image, on screen and as plots |
| III\. Train the CNN       | `MODCLS_TRAIN.grc`   | CNN Trainer → progress displays                                                           | Trained model, report, confusion matrix and curves            |
| IV\. Predict in real time | `MODCLS_PREDICT.grc` | Deep Radio<sup>®</sup> Source → Frequency Xlating FIR Filter → Rational Resampler → CNN Predictor     | Live class, confidence and probabilities                      |
| No radios                 | `MODCLS_SIM.grc`     | Modulation Generator → Throttle → Rotator → + Noise → Dataset Collector and CNN Predictor | Stages I and IV with simulated signals                        |

**Required hardware:** the Deep Radio<sup>®</sup> Transmitter and the Deep Radio<sup>®</sup> Receiver (the Deep Radio<sup>®</sup> Receiver, the Deep Radio<sup>®</sup> Source), with antennas or a cable and a 30–40 dB attenuator. `MODCLS_CHECK`, `MODCLS_TRAIN` and `MODCLS_SIM` need no radio.

**Required software:** YESDR Studio, and in the same Python: TensorFlow (Keras), scikit-learn, SciPy and Matplotlib:

```bash
$ python3 -m pip install tensorflow scikit-learn scipy matplotlib
```

Over the air, transmit only in the licence-exempt band 865–867 MHz at low power; the flowgraphs use 866 MHz. With a cable, put a 30–40 dB attenuator between the two radios.

All files are read and written relative to the folder of the flowgraphs: the dataset in `training_data/<class>` and `testing_data/<class>`, and the model in `modcls_model`. Run all the flowgraphs from the same folder (the folder of the `.grc` files is the working folder when YESDR Studio runs them).

#### The transmitter: MODCLS_TX

The **Modulation Generator** block sends random data in the modulation chosen in the **Modulation** list, at 50 kbaud. At the transmitter sample rate of 2 MS/s, each symbol lasts 40 samples; at the 200 kS/s of the dataset, 4 samples. Its output has an average power of 1; the **Multiply Const** block scales it by 0.4, so that even the peaks of 64QAM (3.1) stay below 1, and the Deep Radio<sup>®</sup> Sink transmits it at 866 MHz with the **TX VGA gain**. The class numbers follow the alphabetical order in which the CNN Trainer numbers the class folders.

**The seven modulations of the Modulation Generator**

| **No.** | **Class** | **Symbols**                           | **Pulse shape**                                           |
|:--------|:----------|:--------------------------------------|:----------------------------------------------------------|
| 0       | 16QAM     | 4 bits: 4 × 4 grid                    | Root-raised-cosine, roll-off 0.35                         |
| 1       | 64QAM     | 6 bits: 8 × 8 grid                    | Root-raised-cosine, roll-off 0.35                         |
| 2       | BPSK      | 1 bit: +1 or −1                       | Root-raised-cosine, roll-off 0.35                         |
| 3       | CPFSK     | 1 bit: frequency up or down           | Rectangular frequency pulse, *h* = 0.5 (MSK)              |
| 4       | GFSK      | 1 bit: frequency up or down           | Gaussian frequency pulse, BT = 0.35, *h* = 1.0            |
| 5       | GMSK      | 1 bit: frequency up or down           | Gaussian frequency pulse, BT = 0.3, *h* = 0.5 (as in GSM) |
| 6       | QPSK      | 2 bits: phase π/4, 3π/4, 5π/4 or 7π/4 | Root-raised-cosine, roll-off 0.35                         |

For PSK and QAM, the symbols *a*~k~ are spaced *N* samples apart and filtered with the root-raised-cosine pulse *p*\[*n*\]. For the three FSK classes, the symbols *a*~k~ = ±1 are filtered with the frequency pulse *g*\[*n*\] (rectangular for CPFSK, Gaussian for GFSK and GMSK, with a unit area per symbol), and the phase grows by π*h* per symbol:

$$x[n] = \sum _{k} a_{k} p[n - kN],\qquad x_{\mathrm{FSK}}[n] = \exp ( j\varphi [n] ),\quad \varphi [n] = \varphi [n-1] + \frac{\pi h}{N} \sum _{k} a_{k} g[n - kN]\tag{44.12}$$ The modulation index *h* sets the frequency deviation, ±*h*/(2*T*) (±12.5 kHz for *h* = 0.5 and ±25 kHz for *h* = 1 at 50 kbaud). All seven signals fit within ±40 kHz, well inside the ±90 kHz passband of the receiver.

#### I. Dataset collection: MODCLS_COLLECT

1.  On the Deep Radio<sup>®</sup>, open `MODCLS_TX.grc` and run it: carrier 866 MHz, TX VGA gain about 30 dB, **Modulation** 2 BPSK.

2.  On the receiver, open `MODCLS_COLLECT.grc` and run it at the same carrier. Set **Deep Radio<sup>®</sup> Receiver gain** so that the signal in the **Received band** display is 20–30 dB above the noise, at 0 Hz. If it is off centre, move **Fine tune** (in 100 Hz steps) until it is centred: the frequency offset that remains should be below about 500 Hz, because a rotating constellation is much harder to classify (see the results below). Note the Fine tune value and use it again in `MODCLS_PREDICT`.

3.  Set **Modulation being transmitted** to the same class (2 BPSK) and **Record captures** to On. The status line counts the captures, for example `Recording BPSK: 212 / 500 captures (160 training, 52 testing)`; 500 captures take about 2 minutes.

4.  When the status line shows `BPSK complete`, change the modulation at the transmitter, choose the same class at the receiver, and wait again. The flowgraph keeps running. Repeat for all seven classes (or for the classes you want to use; at least two).

5.  Close the flowgraph. The folder now holds `training_data/<class>` with 375 files and `testing_data/<class>` with 125 files for every class.

**Dataset Collector parameters**

| **Parameter**       | **Value**                  | **Meaning**                                                                                      |
|:--------------------|:---------------------------|:-------------------------------------------------------------------------------------------------|
| classname           | set by the Modulation list | Class folder name; must match the transmitted modulation                                         |
| samples_per_capture | 50000                      | Samples in one capture: 0.25 s at 200 kS/s (480,000 samples at 1.92 MS/s before the rate change) |
| num_captures        | 500                        | Captures per class                                                                               |
| train_ratio         | 0.75                       | Share of the captures saved for training (375 of 500); the rest (125) are for testing            |
| output_dir          | ’.’                        | Folder in which training_data and testing_data are made (the folder of the flowgraph)            |
| record              | Record captures            | Off: nothing is saved (use it while tuning); On: captures are saved                              |

**How it works.** The receiver SDR runs at *f*~s~ = 1.92 MS/s and is tuned 250 kHz below the carrier, to keep its DC spike off the signal. (The receiver's driver accepts only certain rates, among them 1.92, 2.048 and 2.56 MS/s but not 2.4 MS/s; none of them divides by a whole number to 200 kS/s, so the rate is changed in two steps.) The **Frequency Xlating FIR Filter** shifts the carrier to 0 Hz, low-pass filters it (90 kHz) and keeps one sample in 8, giving 240 kS/s; the **Rational Resampler** then multiplies the rate by 5/6, giving the 200 kS/s of Equation (47.4) and of the other methods. A capture of 50,000 samples is therefore still 0.25 s of signal. The filter is the anti-aliasing filter of the decimation, and because the same chain is used in `MODCLS_PREDICT`, the network sees the same kind of samples in training and in use.

The **Dataset Collector** block cuts the samples into captures of 50,000. It rejects a capture that holds NaN or Inf values or only zeros, and sends each capture to the training or the testing folder at random, but so that exactly 375 of the 500 go to training. The files are written by a background thread, so the flow of samples never waits for the disk. Files already in the folders are counted, so a class can be collected in several runs; once a class has 500 files, nothing more is saved for it. The file format, `samples-<random id>.npy` with 50,000 complex64 samples, is the same as in Methods 1 and 2, so the datasets of all methods can be mixed.

#### II. Checking a capture: MODCLS_CHECK

1.  Open `MODCLS_CHECK.grc` (no radio is needed) and run it.

2.  Choose the **Folder** (training_data or testing_data) and the **Class**, and move **File number** to choose a capture. The status line shows the file name, its length and the minimum, maximum, mean and standard deviation of I and Q.

3.  Look at the displays: I and Q against time, the samples in the IQ plane, the spectrum, and the two halves of the network input, the I and the Q channel of the 28 × 28 × 2 image.

4.  Five plots of the capture are also saved, in `<folder>/<class>/plots/<file name>/`: `I_waveform.png`, `Q_waveform.png`, `IQ_combined.png`, `I_image.png` and `Q_image.png`, the same views as Figures 47.7 to 46.9.

**How it works.** The **Capture Viewer** block opens the chosen `.npy` file with NumPy and plays it in a loop at 200 kS/s (paced by the Throttle block). Its second and third outputs play the first 784 samples as the network sees them: the I values and the Q values, divided by their RMS value (Equation 47.13), 28 per row, for the two raster displays. Captures of PSK and QAM look like noise-like bursts; the three FSK classes have a constant envelope, so their I and Q are sinusoids of slowly changing frequency.

#### III. Training the CNN: MODCLS_TRAIN

1.  Open `MODCLS_TRAIN.grc` and run it. Training starts at once, in the background.

2.  The status line shows the steps: \[1\] checking the folders, \[2\] loading the classes, \[3\] building the CNN, \[4\] one line per epoch with the training and the validation accuracy, \[5\] testing. The **Training progress** display shows the epoch and the accuracies, and the **Accuracy after each epoch** display draws the learning curves as they grow.

3.  When the status line shows `TRAINING COMPLETED` and the test accuracy, close the window. (Closing it earlier stops training after the current batch; the best model so far is kept.)

4.  Open the folder `modcls_model` and look at `classification_report.txt`, `ConfusionMatrix.png`, `Accuracy.png` and `Loss.png`.

The variables of the flowgraph set the folders (**training_dir**, **testing_dir**, **model_dir**), the maximum number of **epochs** (70), the **batch_size** (128) and **images_per_file** (16).

**How it works.** The **CNN Trainer** block trains in a separate thread, so the window stays responsive, and outputs its progress every 0.1 s. Its steps are:

-   **Classes.** It uses the class folders found in *both* the training and the testing folder, in alphabetical order (16QAM, 64QAM, BPSK, CPFSK, GFSK, GMSK, QPSK for all seven). At least two classes are needed.

-   **Images.** From each capture it takes **images_per_file** = 16 pieces of 784 consecutive samples, starting at random places in the 50,000 samples, and turns each into a 28 × 28 × 2 image, as in the RF-to-matrix conversion: channel 0 holds I and channel 1 holds Q, row by row. Because the pieces start anywhere, the symbols fall at every possible position in the image, as they do in live signals. 375 captures of a class give 6,000 training images. Files that are not complex, too short or hold NaN/Inf values are skipped.

-   **Normalisation.** Every image is divided by its own RMS value, so the input has the same scale whatever the transmit power, the distance and the receiver gain:

$$\mathbf{x} \leftarrow \mathbf{x} / x_{\mathrm{RMS}},\qquad x_{\mathrm{RMS}} = \sqrt{\frac{1}{1568} \sum _{i} x_{i}^{2}}\quad \text{(over the 784 I and 784 Q values of the image)}\tag{44.13}$$

-   **Validation split.** 20% of the training images are kept for validation, with the same class mix (stratified split).

-   **Model.** The CNN of the CNN architecture section: three 3 × 3 convolution layers (128, 64, 64 filters) with max pooling, a 128-neuron dense layer and a softmax output with one neuron per class, trained with Adam and the categorical cross-entropy of Equation (47.8).

-   **Stopping early.** Training stops when the validation loss has not improved for 10 epochs, and the best weights are restored. The model with the best validation accuracy is saved during training.

-   **Evaluation.** The model is tested on the images of the testing folder; the classification report (Equations 47.9–47.11) and the confusion matrix are saved.

**Files saved by the trainer in modcls_model**

| **File**                                      | **Contents**                                                                                    |
|:----------------------------------------------|:------------------------------------------------------------------------------------------------|
| `DeepRadio_CNN.keras`                         | Model with the best validation accuracy (used by the predictor)                                 |
| `DeepRadio_CNN_Final.keras`                   | Model at the end of training (best weights restored)                                            |
| `classification_report.txt`                   | Precision, recall and F1 score per class, test loss and test accuracy                           |
| `ConfusionMatrix.png`, `confusion_matrix.csv` | Confusion matrix of the testing images                                                          |
| `Accuracy.png`, `Loss.png`                    | Training and validation curves                                                                  |
| `class_mapping.json`                          | Class number → class name (read by the predictor)                                               |
| `configuration.json`                          | Classes, input shape, images per file, normalisation, epochs run, test results and image counts |

#### IV. Real-time prediction: MODCLS_PREDICT

1.  Transmit one of the modulations with `MODCLS_TX.grc`.

2.  Open `MODCLS_PREDICT.grc` on the receiver and run it with the same carrier, gain and fine tune as for the dataset. The status line shows `Model loaded: 7 classes (0 16QAM, 1 64QAM, …)`.

3.  Four times a second, the status line shows the prediction and the probability of every class, for example `Prediction: GMSK (98.7 %). 16QAM 0.0 64QAM 0.0 …`. The **Probability of each class** display shows the same as bars at class numbers 0–6, and **Predicted class over the last 10 s** shows how steady the decision is.

4.  Set **Modulation being transmitted** to the true class: the flowgraph then counts how often the prediction is right (**correct (%)**). Change the modulation at the transmitter and watch the prediction follow.

5.  Move the receiver away from the transmitter, or lower the TX VGA gain, and note the SNR at which the predictions start to fail.

**How it works.** The receiver chain is the same as in `MODCLS_COLLECT`. Every 0.25 s the **CNN Predictor** block takes 4 × 784 consecutive samples, makes four images exactly as the trainer does (including Equation 47.13), runs the CNN on them in a background thread and averages the four sets of class probabilities; the class with the highest average is the prediction, and its probability is the confidence. It reads the class names from `class_mapping.json`, so a model trained on any set of classes can be used, and it loads the model again whenever `DeepRadio_CNN.keras` changes, so a newly trained network is used without restarting the flowgraph. If the computer is too slow, captures are skipped and counted on the status line.

#### Without radios: MODCLS_SIM

`MODCLS_SIM.grc` replaces the two radios with a simulation at 200 kS/s, the rate of the dataset: the **Modulation Generator** (4 samples per symbol), a **Rotator** for the carrier frequency offset, and Gaussian noise of power 10^−SNR/10^ (the signal power is 1). It contains both the Dataset Collector and the CNN Predictor.

1.  Run `MODCLS_SIM.grc`. Set **SNR** to 15 dB, **Frequency offset** to 200 Hz and **Simulation speed** to 5 ×.

2.  With **Modulation sent** at 0 16QAM, set **Record captures** On. While it records, move the SNR slider slowly between 0 and 20 dB and the frequency offset between −500 and +500 Hz, so that the dataset covers a range of conditions. When the class is complete, choose the next modulation; the collector follows it.

3.  When all seven classes are complete, run `MODCLS_TRAIN.grc` (in the same folder).

4.  Back in `MODCLS_SIM`, set Record Off. The predictor loads the new model. The true class is the modulation sent, so **correct (%)** is filled in by itself: lower the SNR step by step and record the accuracy of every class.

#### Troubleshooting

| **Symptom**                               | **What to check**                                                                                                                                   |
|:------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------|
| Status line says “Record is Off”          | Set Record captures On once the signal is centred and strong.                                                                                       |
| The counts do not grow                    | The class is already complete (500 files): choose the next class, or delete its folders to collect it again.                                        |
| `No .npy captures` in MODCLS_CHECK        | The flowgraph was run from another folder; open the `.grc` files from the folder that holds `training_data`.                                        |
| `TRAINING ERROR: ModuleNotFoundError`     | Install TensorFlow and scikit-learn in the Python that YESDR Studio uses.                                                                           |
| “at least two classes are needed”         | Collect at least two classes; a class counts only if it has files in both training_data and testing_data.                                           |
| Predictor: “No trained model yet”         | Run MODCLS_TRAIN first, from the same folder; the predictor loads the model as soon as it appears.                                                  |
| Good test accuracy, poor live predictions | Use the same carrier, gain and fine tune as for the dataset; a different frequency offset or a much lower SNR than in training lowers the accuracy. |

#### Changes from the earlier flowgraphs

These flowgraphs replace `embeddedPythonBlockDeepRadioSource/Processing/Train/Prediction.grc`, keep their four stages and the CNN, and remove the problems found in them:

-   **Decimation.** The collector decimated with a FIR filter and the predictor with an IIR filter, so the network saw different signals in training and in use. Both now get the samples from the same Frequency Xlating FIR Filter and Rational Resampler.

-   **Normalisation.** The trainer divided the inputs by the RMS value of the whole training set, but the predictor did not normalise at all. Now every image is divided by its own RMS value (Equation 47.13), in the trainer and in the predictor, so the gain does not matter.

-   **Classes.** The predictor had a fixed list of seven classes and stopped with an error for a model with another number of outputs. It now reads the classes from `class_mapping.json`.

-   **More training images.** Only the first 784 of the 50,000 samples of each capture were used. The trainer now takes 16 images from each capture, at random places.

-   **Live displays.** Predictions were only printed in the terminal; the predictor now drives a status line, a probability display, a class-against-time display and an accuracy count.

-   **No blocked samples.** The collector saved files inside the flow of samples, which paused it; files are now written by a background thread.

-   **Trainer start.** The trainer had no ports, so in some versions it never started; it now has outputs that drive the progress displays.

-   **Settings and paths.** The receiver's driver refuses 2.4 MS/s; the receiver now runs at 1.92 MS/s and resamples to 200 kS/s. The frequency plot used a wrong sample rate (32 kHz), the printed frequency was only a label, and folders were fixed to `/home/chandharlabs`. All paths are now relative to the flowgraph folder, and all rates are set in one place.

#### Results in simulation

The whole chain was run in simulation with the blocks of `MODCLS_SIM` and `MODCLS_TRAIN`: 400 captures per class (300 for training, 100 for testing), each with a new SNR between 0 and 20 dB, a new frequency offset within ±500 Hz and a random carrier phase. With 16 images per capture, the trainer had 26,880 images for training, 6,720 for validation and 11,200 for testing. Training stopped after 18 epochs (the validation loss was lowest after epoch 8), about 10 minutes on a two-core computer, with a test accuracy of 83.2 %. Figure 47.11 shows the accuracy on new signals at fixed SNRs, with random symbol timing, as the live predictor sees them.

![CNN classifier in simulation: (a) accuracy against SNR, with one image per decision and with four averaged as in the CNN Predictor; (b) confusion matrix at 10 dB](images/exp47-fig1.webp)

*Figure 47.11: CNN classifier in simulation: (a) accuracy against SNR, with one image per decision and with four averaged as in the CNN Predictor; (b) confusion matrix at 10 dB*

-   **Five classes are recognised almost perfectly.** BPSK, QPSK and the three FSK classes are classified correctly in 99.9–100 % of the decisions from 5 dB upwards, and on average in 96 % at 0 dB. The FSK classes have a constant envelope and differ in how fast and how smoothly the phase turns; BPSK stays on a line through the origin and QPSK on four points of a circle.

-   **16QAM and 64QAM are confused.** Even at 25 dB, 16QAM is recognised in only 42 % of the decisions and 64QAM in 77 %; at 10 dB (Figure 47.11b) 61 % of the 16QAM signals are taken for 64QAM. Both are grids of points with the same average power, a small frequency offset slowly turns both grids, and 196 symbols of one image hold only about 12 of each of the 16 points of 16QAM and 3 of each of the 64 points of 64QAM. This is a known weakness of CNNs on raw IQ samples; the classifier would need longer inputs, or the constellation after synchronisation, to separate them.

-   **Averaging helps at low SNR.** Four images per decision (15.7 ms of signal) raise the accuracy of all seven classes from 70 % to 77 % at 0 dB, but by only 1–2 percentage points from 10 dB upwards, where the remaining errors are the QAM confusion, which more images of the same kind do not remove. Overall the accuracy settles at about 87–88 % from 10 dB.

-   **The frequency offset matters.** In a run in which the offsets went up to ±2 kHz (and with half as many captures), the accuracy at 20 dB fell to 70 %, and QPSK was recognised in only 10 % of the decisions, mostly as 64QAM: within the 3.9 ms of one image a constellation then turns by up to 7.8 revolutions (2 at ±500 Hz) and smears into a ring. This is why the procedure asks for the signal to be centred with Fine tune.

-   **The network learns what the dataset holds.** In a first run, every image started at a multiple of four samples, so the symbols always sat at the same places in the image. The network trained on those images recognised BPSK in only about a third of the decisions when the timing was different, and took it for QPSK in half of them. Taking the images at random places in the capture removed the problem; in the same way, a network trained at one gain, one offset or one SNR range should be expected to work well only near them.

Over the air, the transmitter and receiver radios add their own impairments (frequency offset, sample-clock offset, phase noise and multipath). Compare your confusion matrix with Figure 47.11b: the same QAM confusion is expected, and the other classes should stay close to 100 % when the signal is centred and well above the noise.

### Method 4: Simulation-based Classification on Kaggle (No Hardware)

The classifier can also be trained and tested on simulated signals, with no hardware, using the Kaggle notebook `prepare_train_test_predict_OFDM_simulation.ipynb`. The notebook has four modes, selected in the *define functions, mode, parameter* cell and in the execution-mode cell.

#### A. Dataset generation

1.  In the *define functions, mode, parameter* cell, set the mode to `prepare` and enter the SNR (dB).

2.  In the *Main code to prepare, train, test, and predict* cell, enter the class names and the number of training and testing signals.

3.  Select `prepare` as the execution mode.

4.  Click **Save Version**. Download the dataset from the output of the saved version.

#### B. Training

1.  Upload the generated dataset into the same notebook.

2.  Set the mode to `train` and enter the DIM1, DIM2 and DIM3 values (the input dimensions).

3.  In the main code cell, paste the training dataset path into the train path line.

4.  Select `train` as the execution mode and click **Save Version**. Download the generated model from the output of the saved version.

#### C. Testing

1.  Upload the generated model into the same notebook.

2.  Set the mode to `test`, paste the testing dataset path into the test path line, and enter the paths of the model and its history.

3.  Select `test` as the execution mode and run the notebook. The loss vs epoch and accuracy vs epoch plots and the confusion matrix are displayed.

#### D. Prediction

1.  Set the mode to `predict`.

2.  Paste the prediction dataset path into the test path line, and enter the paths of the model and its history.

3.  Give the path of the prediction samples, select `predict` as the execution mode and run the notebook. The prediction results are displayed.

## Conclusion

Modulation classification identifies how a signal was modulated from its IQ samples alone. With Deep Radio<sup>®</sup>, BPSK, QPSK and GMSK waveforms are transmitted at 810 MHz, and the received samples are decimated and reshaped into 28 × 28 × 2 images. A CNN with three convolution layers and 244,739 parameters then classifies them. At test position 1 it reached 99.5% accuracy, and it also recognises the GMSK modulation of live GSM base stations.
