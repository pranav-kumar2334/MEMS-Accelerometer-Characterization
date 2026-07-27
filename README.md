# MEMS Accelerometer Characterization

## Overview

This repository contains the work carried out during my Summer Internship at the **MEMS Characterization Laboratory (QUARG)**. The project focused on the experimental characterization of a MEMS accelerometer through static and dynamic testing using precision laboratory equipment and MATLAB-based signal processing.

## Objectives

- Acquire accelerometer data using an SPI interface
- Perform static characterization using +1 g, 0 g and −1 g measurements
- Perform dynamic characterization using a vibration table
- Analyze sensor performance using DSP techniques
- Compare experimental results with the Safran MS1030 reference accelerometer

## Signal Processing

The acquired data was analyzed in MATLAB using:

- Fast Fourier Transform (FFT)
- Power Spectral Density (PSD)
- Noise Spectral Density (NSD)
- Allan Variance
- Digital Filtering

## Parameters Evaluated

- Bias
- Sensitivity
- Bias Stability
- Noise Density
- Noise-in-Band
- Quantization Noise
- Velocity Random Walk (VRW)
- 3 dB Bandwidth

## Repository Contents

```
docs/
Internship_project_final.pdf
```

## Tools & Technologies

- MATLAB
- SPI Communication
- MEMS Accelerometer
- Rate Table
- Vibration Table
- Digital Signal Processing (DSP)

## Disclaimer

This repository contains documentation prepared for educational and portfolio purposes. Proprietary or confidential information has not been included.
