# Multimodal Deep Learning Framework for PTSD Detection during Sleep via EEG and Biosignal Fusion

## Introduction
This project presents a **hybrid deep learning framework** for the automated detection of **Post-Traumatic Stress Disorder (PTSD)** from physiological sleep data. Using **electroencephalography (EEG)** and **electrocardiography (ECG)** signals, our model identifies key biomarkers such as **elevated theta power** and **heart rate variability (HRV) dysregulation**.  
The goal is to provide an **objective, non-invasive, and scalable diagnostic tool** that can improve the accuracy of PTSD detection in **clinical settings** and **wearable devices**.


## Key Features
- **Hybrid CNN-BiLSTM Model**: Combines a convolutional neural network (CNN) for extracting spatial features from EEG spectrograms and bidirectional LSTM networks for modeling temporal dependencies.  
- **Multi-head Attention Mechanism**: Employs an attention mechanism to intelligently fuse EEG and HRV features, prioritizing the most informative data for detection.  
- **Multimodal Data Preprocessing**: Implements a complete pipeline for transforming raw PSG data into usable features for the model.  
- **Robust Evaluation**: Uses a subject-independent data split to ensure the model's generalizability to new individuals.


## Methodology
This project was developed based on four main stages:

1. **Data Preprocessing**  
   EEG signals are converted into **time-frequency spectrograms**, and HRV features (e.g., RMSSD, LF/HF ratio) are extracted from the ECG signal.

2. **Model Architecture**  
   The model consists of:
   - A deep **CNN** for processing EEG spectrograms
   - Two parallel **BiLSTMs** for modeling the EEG and HRV sequences
   - An **attention layer** for fusion

3. **Data Fusion Strategy**  
   A **Multi-head Attention** mechanism is used for dynamic feature fusion, allowing the model to focus on the most critical parts of the data.

4. **Training and Evaluation**  
   The model is trained using a **class-weighted cross-entropy loss** to handle class imbalance.  
   Performance is evaluated using **Accuracy**, **F1-score**, and **AUC** metrics.


## Installing Dependencies

``` pip install -r requirements.txt ```

## Running the Model

After placing the .edf files and labels.csv in the data/ folder, run
``` python -m src.train_evaluate ```
This script will train and evaluate the model, and save the results in the results/ folder.


## License

This project is licensed under the Apache License 2.0.
For more details, see the LICENSE file.


## Acknowledgments

This project was inspired by published research on PTSD detection and developed using data from the Amsterdam UMC.#
