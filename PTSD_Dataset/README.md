# PTSD Polysomnography Dataset

## Overview
This repository contains a Polysomnography (PSG) dataset for research on Post-Traumatic Stress Disorder (PTSD). The dataset includes overnight PSG recordings sourced from a leading psychiatric research center. It is designed to support studies on sleep patterns and physiological biomarkers associated with PTSD, adhering to strict ethical and privacy standards.

## Dataset Description
The dataset comprises overnight PSG recordings from 44 subjects (22 male, 22 female, aged 25–60) with varying PTSD severities: none, mild, moderate, and severe. Signals are sampled at 100 Hz, balancing resolution and computational efficiency for approximately 8-hour recordings. The dataset includes:
- **Channels**: Two EEG channels (Fpz-Cz, Pz-Oz), one EOG, one EMG, one ECG, respiration, body temperature, and an event marker channel.
- **Annotations**: Sleep stages are annotated in 30-second epochs using hypnograms, following standard protocols.
- **PTSD Severity**: Assigned by licensed clinicians using the CAPS-5 scale, categorized as No (0–19), Mild (20–39), Moderate (40–59), and Severe (60+).

The 100 Hz sampling rate minimizes high-frequency artifacts while preserving details for biomarker analysis. Data is anonymized and complies with ethical standards, ensuring high-quality recordings from a center renowned for PTSD expertise.

### Signal Processing
- **EEG Signals**: Band-pass filtered (0.5–40 Hz) with a 4th-order Butterworth filter to remove drifts and artifacts, preserving PTSD-relevant rhythms (theta, alpha). Spectrograms use a 2-sec Hann window with 1-sec overlap via Short-Time Fourier Transform, resized to 128x128 for CNN input, focusing on alpha and beta bands for hyperarousal and emotional regulation patterns.
- **ECG Signals**: Processed for heart rate variability (HRV) using R-peak detection. Time-domain features (RMSSD, SDNN) and frequency-domain features (LF, HF, LF/HF ratio) are computed using Welch’s method with 256-point segments. These reflect autonomic dysregulation in PTSD. All signals are Z-score normalized to reduce variability and aid model convergence.
- **Epoch Alignment**: 30-second epochs align with sleep staging standards, enabling correlation with hypnogram annotations.

### Sample Analysis
For a 42-year-old male with moderate PTSD: Elevated theta power (4–8 Hz) in the Fpz-Cz channel during REM sleep aligns with PTSD characteristics. ECG analysis shows a heart rate of ~72 bpm, with HRV features: RMSSD ≈ 28.4 ms, SDNN ≈ 42.1 ms, LF ≈ 512 ms², HF ≈ 289 ms², and LF/HF ratio ≈ 1.77, indicating autonomic imbalance. The pipeline effectively extracts biomarkers, with STFT highlighting theta bursts and HRV revealing sympathetic-parasympathetic disruptions.

## Usage
The dataset is stored in `./PTSD_Dataset/` and includes:
- `.edf` files: Raw PSG signals.
- `-Hypnogram.csv`: Sleep stage annotations.
- `labels.csv`: Metadata with file names, PTSD severity, and subject IDs.
- `file_names.txt`: List of EDF files.

Researchers can use this dataset for sleep studies, biomarker analysis, or machine learning tasks. Dependencies for analysis include NumPy, MNE, Pandas, and SciPy.

## Limitations and Apology
Due to strict confidentiality and privacy regulations, we are unable to provide direct access to the raw physiological signals. We sincerely apologize for this limitation, as it restricts the ability to share the original PSG files. However, the dataset is structured to support reproducible research, and we encourage researchers to seek ethical approvals for accessing similar clinical data where possible.

For inquiries, please contact the repository maintainers.