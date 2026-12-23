# DC Motor Condition Monitoring Using Machine Learning

## Project Overview

This project focuses on developing a machine-learning-based condition-monitoring framework for a DC motor using current signature analysis. Motor current signals are acquired using an ACS712 current sensor and an Arduino Mega 2560-compatible board, followed by data processing and anomaly detection using Python.

The project explores unsupervised machine learning techniques to identify deviations in motor operating patterns. Two algorithms, Isolation Forest and One-Class Support Vector Machine (OCSVM), are implemented and compared to analyse their anomaly-detection behaviour.

## Objectives

- Acquire motor current signals using a low-cost sensor-based measurement system.
- Analyse current signal characteristics under predominantly healthy operating conditions.
- Extract statistical and frequency-domain features from segmented current signals.
- Implement unsupervised machine learning algorithms for anomaly detection.
- Compare Isolation Forest and One-Class SVM based on anomaly-flagging behaviour.
- Investigate the potential of current signature analysis for DC motor condition monitoring.

## Methodology

1. **Data Acquisition:** Motor current is measured using an ACS712 5 A current sensor connected to an Arduino Mega 2560-compatible board.
2. **Data Logging:** The acquired sensor measurements are transmitted through serial communication and recorded as timestamped CSV files using Python.
3. **Preprocessing:** The recorded data is validated, organized by recording session and divided into approximately 2-second windows.
4. **Feature Extraction:** Sixteen statistical and frequency-domain features are extracted from each window, including standard deviation, AC RMS, peak-to-peak amplitude, interquartile range, skewness, kurtosis, spectral centroid and frequency-band energy.
5. **Model Development:** Isolation Forest and One-Class Support Vector Machine are implemented independently using the extracted feature matrix.
6. **Evaluation:** Both algorithms are compared using normal-window acceptance rate, anomaly-flagging rate and recording-level anomaly statistics.

## Hardware and Software Tools

**Hardware**
- 12 V, 500 RPM geared DC motor
- L298N motor driver
- ACS712 5 A current sensor
- Arduino Mega 2560-compatible development board

**Software and Technologies**
- Python
- NumPy
- Pandas
- SciPy
- Scikit-learn
- Matplotlib
- Arduino IDE
- Machine Learning
- Digital Signal Processing
- Current Signature Analysis

## Results

The experimental dataset consisted of 270 feature windows extracted from ten recordings predominantly representing healthy DC motor operation. The extracted 16-dimensional feature matrix was evaluated using Isolation Forest and One-Class SVM.

| Evaluation Metric | Isolation Forest | OCSVM |
|---|---:|---:|
| Total windows | 270 | 270 |
| Normal windows | 257 | 228 |
| Anomalous windows | 13 | 42 |
| Normal-window acceptance | 95.19% | 84.44% |
| Anomaly-flagging rate | 4.81% | 15.56% |
| Mean recording-level anomaly rate | 4.8420% | 15.4167% |
| Standard deviation | 4.7759 pp | 9.6401 pp |

**Key Observations**

- Isolation Forest accepted 95.19% of the evaluated windows as normal.
- OCSVM flagged a higher proportion of windows as anomalous compared with Isolation Forest.
- Isolation Forest exhibited a lower mean recording-level anomaly rate and lower variation across recordings.
- The results demonstrate the applicability of unsupervised learning for identifying deviations in DC motor current signatures.

**Note:** The available dataset predominantly contains healthy operating recordings. Therefore, anomaly flags indicate deviations from learned operating patterns and should not be interpreted as confirmed physical motor faults. Verified fault-detection accuracy has not yet been established.

## My Contribution

- Developed the experimental DC motor current-monitoring setup using an ACS712 current sensor, Arduino Mega-compatible board and L298N motor driver.
- Implemented sensor data acquisition and serial-based data logging using Python.
- Performed signal preprocessing, recording organization and window segmentation.
- Extracted 16 statistical and frequency-domain features from the acquired current signals.
- Implemented and evaluated Isolation Forest and One-Class SVM models.
- Analysed model outputs, compared anomaly-detection performance and generated visualizations for experimental evaluation.

## Repository Contents

The repository is organized to include the following project resources:

- `data/` – Acquired motor-current recordings and permitted sample datasets.
- `notebooks/` – Google Colab notebooks for preprocessing, feature extraction, model development and evaluation.
- `src/` – Python scripts for data acquisition, preprocessing and anomaly detection.
- `results/` – Generated plots, comparison tables and evaluation outputs.
- `hardware/` – Hardware configuration, sensor connections and acquisition details.
- `README.md` – Project description, methodology and experimental findings.

## Future Scope

- Introduce controlled motor-fault conditions and collect fault-labelled current measurements.
- Extend the framework to identify and distinguish different motor fault categories.
- Investigate additional signal-processing and machine-learning techniques.
- Develop a real-time anomaly-monitoring and alert system for DC motor applications.

## Authors

**Shrinithi M**  
**Sam Santhosh S**

Department of Electrical and Electronics Engineering  
Vellore Institute of Technology, Chennai, India
