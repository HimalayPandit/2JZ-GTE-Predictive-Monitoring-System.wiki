# 2JZ-GTE Predictive Monitoring System – Technical Wiki

**Version:** 1.0.0  
**Date:** August 2025   
**License:** MIT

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

The **2JZ-GTE Predictive Monitoring System** is an integrated software suite designed to collect, analyze, and predict behaviors of Toyota’s famed 2JZ-GTE engine in real time. By leveraging a combination of high-frequency sensor data, advanced signal processing, and deep learning (LSTM) models, the system forecasts critical engine parameters and identifies anomalies before they escalate into mechanical failures.

This doc serves as a comprehensive reference for:
- **Engine tuners** seeking proactive fault-prevention insights.  
- **Data scientists** looking to extend or re-train models.  
- **Developers** integrating or customizing the platform.

---

## Objectives & Use Cases

1. **Predictive Maintenance:**  
   - Early detection of turbo degradation, knock events, coolant leaks, and lean/rich AFR excursions.  
2. **Performance Tuning:**  
   - Data-driven mapping adjustments via logged predictions vs. actual sensor readings.  
3. **Safety Monitoring:**  
   - Real-time alerts to driver/ops when thresholds are exceeded.  
4. **Research & Development:**  
   - Testing new sensor modalities or ML algorithms on the 2JZ data corpus.  
5. **Fleet Management:**  
   - Centralized logging of multiple vehicles for aggregate statistics and preventive servicing.

---

## High-Level Architecture

```text
+-------------------------------------------------------------+
|                         Vehicle Sensors                    |
|  (CAN, Analog Inputs, OBD-II, Serial)                      |
+-------------------------------+-----------------------------+
                                ↓
                 +--------------+--------------+
                 |     Data Acquisition Core    |
                 +--------------+--------------+
                                ↓
                 +--------------+--------------+
                 |   Preprocessing & Filtering  |
                 +--------------+--------------+
                                ↓
        +----------------+      ↓       +----------------+
        |  LSTM Forecast |<------------>|  Feature Store |
        +----------------+              +----------------+
                  ↓                            ↓
        +----------------+      ↓       +----------------+
        | Anomaly Engine |<------------>| Rule-Based     |
        +----------------+              +----------------+
                  ↓                            ↓
  +------+   +---------+   +---------+   +---------+   +-------+
  |Logs  |→  |MQTT API|→ |REST API|→ |Dashboard|→|Exports|
  +------+   +---------+   +---------+   +---------+   +-------+


⸻

Sensor Network & Interfaces

Supported Sensors
    •    CAN-based ECU Data:
    •    Engine RPM (PID 0x0C)
    •    Coolant Temp (PID 0x05)
    •    Intake Air Temp (PID 0x0F)
    •    Throttle Position (PID 0x11)
    •    Fuel Trim, MAF, MAP, O₂ Voltage
    •    Analog Sensors:
    •    Aftermarket Wideband O₂ (0-5V)
    •    Boost (0-5V or 0-10V)
    •    Knock sensor (via knock detection interface)
    •    Digital Inputs:
    •    Cam/crank sync pulse
    •    Knock event digital flag

Electrical & Wiring Guidelines
    •    Use shielded twisted-pair for CAN_H/L.
    •    Single-ended analog sensors require stable 5 V reference and solid ground.
    •    Dedicated ADC channels on the MCU for >10 kHz sampling of knock.

Configuration Example (config.yaml)

sensors:
  can0:
    interface: can0
    bitrate: 500000
    pids:
      - id: 0x0C
        name: rpm
      - id: 0x05
        name: coolant_temp
  analog:
    - channel: A0
      name: wideband_afr
      scale: 14.7   # 0-5V → 0-25 AFR
    - channel: A1
      name: boost
      scale: 2.0    # 0-5V → 0-10bar
    - channel: A2
      name: knock_flag
      type: digital


⸻

Data Acquisition Pipeline
    1.    Polling & SocketCAN:
    •    python-can library on Linux opens can0 socket.
    •    Poll interval: 10 ms for critical PIDs.
    2.    Analog Read:
    •    Use ADC chips (MCP3008) over SPI for analog channels at 1 kHz.
    3.    Timestamping:
    •    All readings time-stamped with microsecond resolution.
    4.    Buffering:
    •    Raw data buffered in memory for batch preprocessing.

import can, time
bus = can.interface.Bus(channel='can0', bustype='socketcan')
msg = bus.recv(timeout=0.01)  # block up to 10ms
timestamp = time.time()


⸻

Signal Preprocessing & Feature Engineering
    1.    Digital Filtering:
    •    Butterworth band-pass for knock frequency band (5-7 kHz).
    •    Low-pass filter (<50 Hz) for temperature/pressure smoothing.
    2.    Normalization:
    •    Z-score scaling using rolling μ/σ (window=10 s).
    3.    Feature Extraction:
    •    Rolling mean, std, max, min over 1 s windows.
    •    Derivative features (e.g. d(RPM)/dt).
    4.    Missing Data Handling:
    •    Linear interpolation up to 100 ms gap; flag larger gaps.

⸻

Machine Learning Framework
    •    Language & Libraries: Python 3.11, TensorFlow 2.x, NumPy, Pandas, SciPy.
    •    Model Storage: Saved as model.h5 + scaler.pkl.
    •    Inference Engine: TensorFlow-Lite for on-device CPU.

Model Input Shape
    •    Sequences: 100 timesteps × 10 features (past 1 s at 100 Hz).
    •    Output: Next 1 s forecast of target variables (e.g. RPM, boost, temp).

⸻

LSTM Model Design & Training

from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import LSTM, Dense, Dropout

model = Sequential([
  LSTM(128, input_shape=(100,10), return_sequences=True),
  Dropout(0.2),
  LSTM(64),
  Dense(10)
])
model.compile(loss='mse', optimizer='adam')
model.fit(X_train, Y_train, epochs=50, batch_size=32,
          validation_data=(X_val, Y_val),
          callbacks=[EarlyStopping(patience=5)])
model.save('model.h5')

    •    Loss Function: Mean Squared Error.
    •    Optimizer: Adam, lr=1e-3.
    •    Regularization: Dropout 20%.
    •    Early Stopping: Monitors val_loss.

⸻

Prediction & Forecasting Logic
    •    Online Inference:
    •    Every 100 ms, collect latest 100 samples → predict next 10 samples.
    •    Residual Computation:
    •    residual = |prediction − actual|
    •    If residual > k·σ, flag anomaly.

⸻

Anomaly Detection Strategies
    1.    Threshold-Based:
    •    Per-sensor static thresholds (configurable).
    2.    Statistical Residuals:
    •    Dynamic thresholds: μ + 3·σ of recent residuals.
    3.    Autoencoder Option:
    •    LSTM autoencoder for unsupervised anomaly scoring.
    4.    Rule Engine:
    •    Combine multiple sensor flags via AND/OR logic for composite alerts.

⸻

Alerting & Notification Subsystem
    •    Channels:
    •    MQTT: Publish to broker (topic 2jz/alerts).
    •    REST API: POST JSON to remote server.
    •    Local Files: Rolling CSV/JSON logs.
    •    Alert JSON Schema:

{
  "timestamp": 1691000000.123,
  "type": "anomaly",
  "sensor": "knock_flag",
  "value": 1,
  "residual": 0.45,
  "threshold": 0.30,
  "message": "Knock event detected above residual threshold"
}


⸻

Logging, Storage, & Data Export
    •    Time-Series DB: InfluxDB integration (optional).
    •    Flat Files: Daily CSV with rotation.
    •    Export Tools:
    •    export.py --start 2025-08-01 --end 2025-08-02 --format=json.

⸻

Web Dashboard & Visualization
    •    Framework: React + D3.js single-page app.
    •    Components:
    •    Time-Series Plots: Chart.js or D3 for dynamic graphs.
    •    Gauges: Current value display.
    •    Event Log Table: Filterable alerts.
    •    API Endpoints: /api/data?start=…&end=…, /api/alerts.

⸻

REST & MQTT API Endpoints

Method    Endpoint    Description
GET    /api/data    Fetch sensor timeseries
GET    /api/alerts    Fetch alert history
POST    /api/config    Update thresholds/models
MQTT    2jz/sensors/+    Live sensor topic wildcard
MQTT    2jz/alerts    Alert topic


⸻

Plugin Architecture & Extensions
    •    Directory: plugins/
    •    Interface: Each plugin must define:
    •    init(config)
    •    run(data_point)
    •    shutdown()
    •    Examples:
    •    Custom ML Model Loader
    •    Excel Exporter
    •    Custom Gauge Panel for Dashboard

⸻

Offline Testing & Simulation
    •    Replay Tool: simulate.py --log sample_run.csv
    •    Synthetic Data Generator: For edge-case stress tests.
    •    Visualization: Use Jupyter notebooks to plot anomalies.

⸻

Deployment & Field Integration
    •    Embedded: Raspberry Pi 4 + PiCAN2
    •    Containerized: Docker image for cloud/off-board use
    •    Service: systemd unit file:

[Unit]
Description=2JZ Monitor Service
After=network.target

[Service]
ExecStart=/usr/bin/python /opt/2jz/monitor.py --config /etc/2jz/config.yaml
Restart=on-failure

[Install]
WantedBy=multi-user.target



⸻

Configuration Management
    •    YAML Files: config.yaml, thresholds.yaml
    •    Environment Overrides: Via 2JZ_CONFIG_PATH
    •    Versioning: Store configs alongside code in Git.

⸻

Security & Hardening
    •    TLS for MQTT/REST
    •    SSH Key-only Access
    •    IPTables to restrict ports
    •    Read-only file system for logs

⸻

Performance Benchmarks & Optimization
    •    Inference Latency: ≤25 ms on Pi4
    •    CPU Usage: ~15 % at 100 Hz logging
    •    Memory Footprint: ~200 MB
    •    Disk I/O: ~5 MB/min CSV logging

⸻

Extending to Other Engines
    •    1JZ-GTE / 3S-GTE:
    •    Update engine.type and injector flow in config.
    •    Retrain models on new engine data.
    •    Generic OBD-II: Supports most PIDs across manufacturers.

⸻

Troubleshooting & Diagnostics
    •    No CAN Data: Check wiring, ifconfig can0 up, bus speed.
    •    Model Errors: Validate model.h5 integrity, use python validate_model.py.
    •    Dashboard Fails: Inspect browser console for CORS issues.

⸻

Best Practices & Tuning Tips
    •    Regularly recalibrate sensors every 6 months.
    •    Retrain models after major hardware changes (turbo swap, cam profile).
    •    Use dyno sessions to capture high-load data.

⸻

Roadmap & Future Enhancements
    •    v1.1.0: Add clustering for multi-engine rigs, CAN-over-UDP support.
    •    v1.2.0: Edge TPU acceleration, Android companion app.
    •    v2.0.0: Cloud analytics dashboard, fleet management module.

⸻

Contribution Guidelines
    1.    Fork & clone repository
    2.    Create feature branch
    3.    Write tests & documentation
    4.    Submit PR against develop
    5.    Adhere to PEP8 and project style guide

⸻

References & Further Reading
    •    SAE J1979 OBD-II Standard
    •    TensorFlow LSTM Tutorials
    •    Python-CAN Documentation
    •    D3.js Data Visualization

⸻