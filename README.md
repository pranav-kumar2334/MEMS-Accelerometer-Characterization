# Experimental Characterization and Performance Evaluation of a MEMS Accelerometer

## Overview

This repository presents the work carried out during my summer internship at the **MEMS Characterization Laboratory (QUARG)**. The project focused on evaluating the static and dynamic performance of a MEMS accelerometer through experimental testing and MATLAB-based signal processing.

The characterization involved acquiring accelerometer data under controlled laboratory conditions, processing the data using digital signal processing techniques, and extracting key performance parameters for comparison with a reference-grade accelerometer.

---

## Objectives

- Characterize the performance of a MEMS accelerometer.
- Acquire sensor data through an SPI-based interface.
- Evaluate static and dynamic sensor characteristics.
- Apply DSP techniques for sensor noise analysis.
- Compare experimental results with the Safran MS1030 reference accelerometer.

---

## Experimental Setup

### Hardware
- MEMS Accelerometer
- SPI Data Acquisition System
- Precision Rate Table
- Vibration Table

### Software
- MATLAB

---

## Characterization Performed

### Static Characterization
- +1 g, 0 g and −1 g testing
- Bias estimation
- Sensitivity calculation
- Scale factor evaluation

### Dynamic Characterization
- Frequency response analysis
- 3 dB bandwidth estimation
- Vibration testing

---

## Signal Processing Techniques

The acquired sensor data was analyzed using MATLAB through:

- Data preprocessing
- FFT (Fast Fourier Transform)
- Power Spectral Density (PSD)
- Noise Spectral Density (NSD)
- Allan Variance Analysis
- Signal filtering

---

## Performance Parameters Evaluated

- Bias
- Sensitivity
- Bias Stability
- Noise Density
- Noise in Band
- Quantization Noise
- Velocity Random Walk (VRW)
- 3 dB Bandwidth

---

## Results

The experimentally obtained sensor characteristics were compared with the specifications of the **Safran MS1030 MEMS Accelerometer** to evaluate the overall performance of the sensor.

---

## Repository Structure

```
MEMS-Accelerometer-Characterization
│
├── README.md
├── matlab/
├── figures/
├── docs/
└── sample-data/
```

---

## Skills Demonstrated

- MEMS Sensor Characterization
- SPI Communication
- MATLAB
- Digital Signal Processing
- FFT
- PSD & NSD Analysis
- Allan Variance
- Experimental Testing
- Sensor Performance Evaluation

---

## Disclaimer

This repository contains project documentation and demonstration material prepared for educational and portfolio purposes. Proprietary or confidential information from the internship has not been included.