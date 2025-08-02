# 2JZ-GTE Predictive Monitoring System 
## Technical Wiki

**Version:** 1.2.1  
**Date:** August 2025  
**License:** GNU GPL v3

---

## Table of Contents

1. [System Overview](#system-overview)  
2. [Objectives & Use Cases](#objectives--use-cases)  
3. [High-Level Architecture](#high-level-architecture)  
4. [Sensor Network & Interfaces](#sensor-network--interfaces)  
5. [Data Acquisition Pipeline](#data-acquisition-pipeline)  
6. [Signal Preprocessing & Feature Engineering](#signal-preprocessing--feature-engineering)  
7. [Machine Learning Framework](#machine-learning-framework)  
8. [LSTM Model Design & Training](#lstm-model-design--training)  
9. [Prediction & Forecasting Logic](#prediction--forecasting-logic)  
10. [Anomaly Detection Strategies](#anomaly-detection-strategies)  
11. [Alerting & Notification Subsystem](#alerting--notification-subsystem)  
12. [Logging, Storage, & Data Export](#logging-storage--data-export)  
13. [Web Dashboard & Visualization](#web-dashboard--visualization)  
14. [REST & MQTT API Endpoints](#rest--mqtt-api-endpoints)  
15. [Plugin Architecture & Extensions](#plugin-architecture--extensions)  
16. [Offline Testing & Simulation](#offline-testing--simulation)  
17. [Deployment & Field Integration](#deployment--field-integration)  
18. [Configuration Management](#configuration-management)  
19. [Security & Hardening](#security--hardening)  
20. [Performance Benchmarks & Optimization](#performance-benchmarks--optimization)  
21. [Extending to Other Engines](#extending-to-other-engines)  
22. [Troubleshooting & Diagnostics](#troubleshooting--diagnostics)  
23. [Best Practices & Tuning Tips](#best-practices--tuning-tips)  
24. [Roadmap & Future Enhancements](#roadmap--future-enhancements)  
25. [Contribution Guidelines](#contribution-guidelines)  
26. [References & Further Reading](#references--further-reading)

---

## System Overview

The **2JZ-GTE Predictive Monitoring System** is a diagnostic and anomaly detection suite for Toyota’s 2JZ-GTE engines. It is capable of performing real-time sensor data acquisition, preprocessing, and predictive analysis using machine learning to forecast engine issues before they occur.

The system is developed with:

- A **Flask backend** for APIs and live sensor ingestion  
- A **frontend dashboard** for real-time status and visualization  
- A **CAN/OBD-II data collector**  
- An **LSTM-based predictor**  
- Logging and model retraining capabilities

---

## Objectives & Use Cases

### Objectives

- Predict turbo, knock, and heat-related failures before they escalate.  
- Provide tuners with actionable data.  
- Allow integration into standalone ECUs or ECUs with piggyback sensors.

### Use Cases

- **Engine tuners** requiring predictive alerts before dyno runs  
- **Track-day vehicles** needing proactive monitoring  
- **Custom builds** where baseline behavior deviates from factory norms

---

## High-Level Architecture

```
[ Sensors ] → [ SensorIngestionManager ] → [ Preprocessor ] → [ LSTM Model ]
       ↓               ↓                        ↓                 ↓
    [ Flask API ] ← [ Logger ] ← [ Predictor ] → [ Dashboard ]
```

- **Modular**: Plug-and-play ingestion or simulation.  
- **Scalable**: Add new sensors via `SensorAbstractionLayer`.  
- **Predictive**: ML-based anomaly detection + rule-based fallbacks.

---

## Sensor Network & Interfaces

| Sensor Type      | Interface   | Units     |
|------------------|-------------|-----------|
| RPM              | OBD-II/CAN  | rev/min   |
| Boost            | Analog      | psi / bar |
| AFR (Lambda)     | Wideband    | AFR       |
| Knock            | Audio/ADC   | kV        |
| Oil Temperature  | Analog      | °C        |
| Coolant Temp     | OBD-II/CAN  | °C        |

Custom sensors can be added using the SensorIngestionManager interface.

---

## Data Acquisition Pipeline

1. CAN/OBD-II Decoder  
2. Analog/Digital Sensor Reader  
3. SensorIngestionManager  
4. Time Sync & Packaging  

Supports polling or interrupt-based acquisition. Frequency: 10–50Hz typical.

---

## Signal Preprocessing & Feature Engineering

- Normalization  
- Outlier removal  
- Time-window aggregation  
- FFT for knock signature analysis  
- Derived metrics (e.g., coolant_gradient, boost_spike_index)

---

## Machine Learning Framework

The system uses **LSTM (Long Short-Term Memory)** RNNs trained on time-series data for detecting deviations in the multivariate sensor stream.

- Sliding windows of 60s sensor data  
- Feature dimensionality: 6+  
- Forecast horizon: 3–5s  
- Output: ok, warning, critical

---

## LSTM Model Design & Training

### Architecture

- Input: 6-channel sensor matrix, shape (timesteps, features)  
- Layers:  
  - 2× LSTM (64 units each)  
  - Dropout (0.2)  
  - Dense (softmax or sigmoid)

### Training

- Loss: binary_crossentropy or categorical_crossentropy  
- Optimizer: Adam  
- Evaluation: Precision, recall, F1-score, ROC-AUC

---

## Prediction & Forecasting Logic

1. Collect time-windowed inputs  
2. Predict class + confidence  
3. Update UI + alerting logic  
4. Log prediction metadata

---

## Anomaly Detection Strategies

- Model-based: LSTM prediction deviates from expected values  
- Threshold-based: Exceeding hardcoded sensor bounds  
- Change-rate detection: Rapid change over short intervals

---

## Alerting & Notification Subsystem

**Trigger Types**

- Warning: Early stage anomalies  
- Critical: Imminent failure signals  

**Outputs**

- Frontend banner alerts  
- MQTT messages  
- Webhook integrations (e.g., Discord)

---

## Logging, Storage, & Data Export

Logs are written in JSON lines format:

```json
{
  "timestamp": "2025-08-01T13:45:22Z",
  "rpm": 4800,
  "boost": 14.1,
  "prediction": "warning"
}
```

Can be exported as CSV or imported into Grafana.

---

## Web Dashboard & Visualization

Frontend uses:

- HTML/CSS/JS with Chart.js  
- Live gauge + trend plots  
- Status banners: Healthy, Warning, Failure Risk  
- Mobile-responsive layout

---

## REST & MQTT API Endpoints

### REST API

- `POST /ingest` – Send new sensor data  
- `GET /predict` – Fetch current prediction  
- `GET /status` – System health check

### MQTT Topics

- `2jz/status`  
- `2jz/prediction`  
- `2jz/sensors/#`

---

## Plugin Architecture & Extensions

Supported plugins:

- CANBus replayer for offline datasets  
- Sensor simulation plugin  
- ECMLink and AEM plugin interface (planned)

---

## Offline Testing & Simulation

Includes:

- `test_dataset.csv`  
- `mock_sensor.py`  
- Simulates full end-to-end data flow for development

---

## Deployment & Field Integration

Can be deployed on:

- Raspberry Pi 4 (Raspbian Lite)  
- Laptop or headless Linux box  
- Docker-based container (Dockerfile included)

---

## Configuration Management

Uses `config.py` with environment variables:

```python
MODEL_PATH = os.getenv("MODEL_PATH", "models/2jz_lstm_v1.h5")
LOG_FILE = os.getenv("LOG_FILE", "logs/engine_log.jsonl")
```

---

## Security & Hardening

- Input validation for APIs  
- Sanitized logs  
- Rate limiting & timeouts  
- SSH-only access for deployment targets

---

## Performance Benchmarks & Optimization

- Latency per prediction: ~12ms on i5 CPU  
- Throughput: 60Hz ingestion tested stable  
- Optimized with TensorRT for Jetson Nano (WIP)

---

## Extending to Other Engines

Abstract sensor manager supports:

- Different boost ranges  
- Ignition models  
- Cylinder counts (e.g., 4/6/8 support)

Adapt `SensorMap` and retrain model.

---

## Troubleshooting & Diagnostics

| Symptom             | Cause                  | Resolution                          |
|---------------------|------------------------|-------------------------------------|
| No prediction       | Missing sensor data    | Check OBD or CAN connectivity       |
| False positives     | Model overfitted       | Retrain with dropout or more data  |
| UI not updating     | JS/backend issue       | Check console logs and backend logs|

---

## Best Practices & Tuning Tips

- Use isolated grounds for analog sensors  
- Apply sensor smoothing on input  
- Log under multiple scenarios (idle, WOT, cruise)

---

## Roadmap & Future Enhancements

- Transformer-based model trial (Fall 2025)  
- CANBus learning mode  
- Live OTA model updates  
- Fully modular UI (Vue.js migration)

---

## Contribution Guidelines

1. Fork and clone the repository  
2. Ensure tests pass (`pytest`)  
3. Submit PRs with descriptive titles  
4. Adhere to PEP8

---

## References & Further Reading

- [Toyota Engine Architecture – 2JZ-GTE Service Manual](https://toyota.com)  
- [SAE J1979 OBD-II Standards](https://www.sae.org)  
- [TensorFlow Documentation](https://tensorflow.org)  
- [PyTorch LSTM Time-Series Forecasting](https://pytorch.org/tutorials)  
