# Multimodal Gut Health Sensing
[![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen?style=for-the-badge)](https://gut-motility-calc.preview.emergentagent.com/)
### A Biomedical Engineering Project Exploring Contact and Wearable Sensing Approaches for Gut Health Assessment

## Project Overview
This project explores a multimodal sensing system designed to acquire and analyse physiological signals associated with gastrointestinal activity using contact and wearable biomedical sensors.

The prototype integrates four sensing modalities with an ESP32 microcontroller to collect physiological measurements and visualise data through the ThingSpeak IoT platform.

## Objectives
- Explore multiple sensing modalities for gut health assessment.
- Acquire physiological signals using biomedical sensors.
- Integrate sensors with an ESP32 microcontroller.
- Investigate signal quality, noise and sensor placement challenges.
- Visualise acquired data through an IoT platform.

## Hardware Components

| Component | Purpose |
|---|---|
| ESP32 | Microcontroller and data acquisition |
| MEMS Digital Microphone (INMP441) | Bowel sound acquisition |
| Piezoelectric Sensor | Mechanical vibration sensing |
| EMG Sensor | Abdominal muscle electrical activity |
| MLX90614 | Infrared temperature measurement |
| ThingSpeak | IoT data visualisation |

## System Architecture
The sensors acquire physiological measurements, which are interfaced with the ESP32. The acquired data are transmitted to ThingSpeak for visualisation and monitoring.

## Methodology
1. Sensor setup and integration.
2. Sensor calibration and testing.
3. Physiological signal acquisition.
4. Noise and interference assessment.
5. Data transmission using ESP32.
6. IoT-based data visualisation.

## Technologies
- Biomedical Instrumentation
- ESP32
- Embedded Systems
- Internet of Things (IoT)
- ThingSpeak
- Physiological Signal Acquisition

## Project Scope
This is an exploratory prototype developed for biomedical engineering research and educational purposes. It is not a clinically validated diagnostic device.

## Future Improvements
- Improved sensor calibration.
- Enhanced signal quality and noise reduction.
- Expanded participant testing.
- Improved data visualisation and analysis.

## Author
Arjun Ashokkumar

Biomedical Engineering Graduate
## Live Project Demo

Explore the web-based gut motility calculator:

**[Open Gut Motility Calculator](https://gut-motility-calc.preview.emergentagent.com/)**

- **Paper PDF:** [88(4824)_2.pdf](./88(4824)_2.pdf)  
  *Overview:* Presents a wearable Velcro abdominal belt integrating a MEMS microphone, piezoelectric sensor, EMG electrodes, and an IR temperature sensor with an ESP32 microcontroller for real-time IoT monitoring via ThingSpeak. Evaluated on 30 healthy young adults (fasting vs. postprandial), the system introduces a PCA-based Gut Analysis Index (GAI) and achieves 99.90% accuracy in distinguishing fasting from post-meal states[cite: 17, 20, 21, 22].
