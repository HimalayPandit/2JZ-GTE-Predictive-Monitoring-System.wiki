# 2JZ-GTE Predictive Monitoring System – Professional Setup Guide

**Version:** 1.2.1  
**Audience:** Data Scientists, Tuners, Race Engineers, Embedded Developers, Fabricators  
**Target Environments:** Dyno Cells, Motorsports Applications, Embedded Edge (Raspberry Pi/Jetson), ECU R&D Labs

---

## Table of Contents

1. [Overview](##1-overview)  
2. [System Architecture](##2-system-architecture)  
3. [Hardware Integration](##3-hardware-integration)  
4. [Sensor Wiring and Harness Fabrication](##4-sensor-wiring-and-harness-fabrication)  
5. [Signal Conditioning & Calibration](##5-signal-conditioning--calibration)  
6. [Embedded Software Setup](##6-embedded-software-setup)  
7. [Real-Time Model Inference](##7-real-time-model-inference)  
8. [Dyno Cell & Race Track Deployment](##8-dyno-cell--race-track-deployment)  
9. [Telemetry & Logging](##9-telemetry--logging)  
10. [ECU Piggybacking & CAN Bus Reverse Engineering](##10-ecu-piggybacking--can-bus-reverse-engineering)  
11. [Machine Learning Pipeline & Model Adaptation](##11-machine-learning-pipeline--model-adaptation)  
12. [R&D Hardware Integration (Turbos, Manifolds)](##12-rd-hardware-integration-turbos-manifolds)  
13. [Safety, Compliance, and Grounding Strategy](##13-safety-compliance-and-grounding-strategy)  
14. [Troubleshooting & Diagnostics](##14-troubleshooting--diagnostics)  
15. [Appendices](##15-appendices)

---

## 1. Overview

This system is engineered for the **Toyota 2JZ-GTE** engine with emphasis on:

- Predictive maintenance  
- Real-time anomaly detection  
- Knock recognition  
- Performance telemetry  

Optimized for **Raspberry Pi 4**, **Jetson Nano**, and embedded platforms with **CAN** and **analog I/O** support.

**Use Cases Include:**

- Predictive turbo failure alerts  
- Real-time detonation event logging  
- AFR drift analysis & fuel trim optimization  
- CAN bus signal fusion with analog monitoring

---

## 2. System Architecture

### Input Layer:
- CAN Bus via MCP2515 or PiCAN2  
- Analog Sensors via ADS1115 / MCP3008  
- GPIO-based RPM, crank and cam signals  

### Processing Layer:
- Embedded Python 3.11 runtime  
- Asynchronous sensor polling  
- TensorFlow Lite inference engine (LSTM-based)

### Output Layer:
- MQTT/REST broadcast of alerts  
- WebSocket-based dashboard (Chart.js / D3.js)  
- Persistent logging via Binary CSV and SQLite

---

## 3. Hardware Integration

### CAN Bus Setup:
- Use PiCAN2 or USB2CAN interface (e.g. PCAN-USB)  
- Baud Rate: **500 kbps** typical  
- Verify CAN with:

```bash
$ candump can0
```

### Analog Sensor Setup:
- Use 0–5V output sensors (e.g. AEM MAP, Bosch Knock)  
- ADCs: MCP3008 (SPI, 10-bit) or ADS1115 (I2C, 16-bit)

### RPM / Crank Signal:
- Hall-effect or VR sensor  
- Use level shifter (e.g., Schmitt trigger) to 3.3V GPIO  
- Sample via GPIO interrupt

---

## 4. Sensor Wiring and Harness Fabrication

### Wiring Strategy:
- Use **shielded twisted pair** for analog/knock signal lines  
- Separate **high-current** and **signal wiring**  
- Ground all sensors to **dedicated analog ground rail**

### Connectors:
- Sealed automotive connectors (e.g. AMP Superseal, Deutsch DT)  
- Use **heat-shrink markers** for wire labels

### Example Harness Map:

| Sensor          | Type    | Pinout | Shielding |
|-----------------|---------|--------|-----------|
| BOOST (AEM)     | Analog  | A0     | Yes       |
| KNOCK (Bosch)   | Analog  | A1     | Yes       |
| AFR (PLX/Innov) | Analog  | A2     | Optional  |
| ECT (Toyota)    | Analog  | A3     | No        |
| Crank Hall      | Digital | GPIO18 | No        |

---

## 5. Signal Conditioning & Calibration

### Filtering:
- FIR low-pass for analog: `fc = 100 Hz`  
- High-pass IIR for knock: `band = 5–7 kHz`

### Calibration Example:
```yaml
boost:
  channel: A0
  scale: 2.5
  offset: -1.0
```

### Knock FFT Detection:
- Bandpass window: **5–7 kHz**  
- RMS envelope calculation  
- Threshold comparison to baseline

---

## 6. Embedded Software Setup

```bash
$ git clone https://github.com/MykeHaunt/2JZ-GTE-Predictive-Monitoring-System
$ cd 2JZ-GTE-Predictive-Monitoring-System
$ python3.11 -m venv venv
$ source venv/bin/activate
$ pip install -r requirements.txt
```

### Configuration (`config.yaml`):
```yaml
sample_rate: 1000
mqtt:
  broker: 192.168.0.10
  topic: 2jz/predictive_alerts
```

---

## 7. Real-Time Model Inference

- **Input:** `[rpm, boost, afr, knock, coolant, oil]`  
- **Model:** LSTM or GRU  
- **Engine:** TensorFlow Lite (`tflite_runtime`)  
- **Latency:** < 30ms on Raspberry Pi 4

### Deployment:
- Place model `.tflite` in `/models/`  
- Update `config.yaml`:

```yaml
model_path: models/lstm_v3.tflite
```

---

## 8. Dyno Cell & Race Track Deployment

### Dyno Integration:
- Optoisolated line for dyno pull signal  
- Timestamp each log with pull number  
- Isolate analog lines with **TVS** + **RC snubbers**

### Track Use:
- DC-DC isolated 12V–5V power supply  
- SD card logging + Wi-Fi streaming  
- Optional LTE for remote monitoring

---

## 9. Telemetry & Logging

### MQTT Configuration:
```yaml
broker: 192.168.1.10
topic: 2jz/knock_alert
qos: 1
```

### REST Payload:
```json
{
  "timestamp": "2025-08-02T08:00:00Z",
  "rpm": 6600,
  "boost": 1.5,
  "knock": true,
  "model_score": 0.93
}
```

### Logging Format:
- Binary CSV  
- Optional SQLite backend

---

## 10. ECU Piggybacking & CAN Bus Reverse Engineering

### Interface Options:
- Tap into `CAN_H` and `CAN_L`  
- Use piggyback ECUs (e.g. AEM FIC, Greddy eManage)  
- Reverse engineer CAN IDs via `can-utils`

### PID Discovery:
```bash
$ cansniffer can0
```

### Reverse Engineering Strategy:
- Log multiple sessions  
- Cluster by rate/amplitude  
- Use ML to auto-label unknown PIDs

---

## 11. Machine Learning Pipeline & Model Adaptation

### Training:
- Use **clean dyno logs**  
- Format: timestamped CSV  
- Models: LSTM (primary), Random Forest (baseline)

### Sample Command:
```bash
$ python train_model.py --input logs/pull_01.csv --output models/lstm_v3.tflite
```

### Validation:
- K-fold cross-validation  
- ROC-AUC > 0.85 for knock  
- RMSE threshold for boost drift detection

---

## 12. R&D Hardware Integration

### Turbo Monitoring:
- Shaft speed sensor (e.g. **Honeywell GT101**)  
- EGT sensors pre- and post-turbine  
- Compute **spool acceleration** and **ΔT**

### Manifold Study:
- Thermocouples per cylinder  
- Measure EGT deviation  
- Optimize for < 20°C spread

### Combustion Stability:
- Knock array sensor bank  
- Capture misfires, pre-ignition, unstable combustion

---

## 13. Safety, Compliance, and Grounding Strategy

- All sensors must output within **0–5V**  
- Fuse all 12V/5V supply lines  
- Prefer **star grounding**  
- Use TXL or GXL automotive-grade wire insulation

---

## 14. Troubleshooting & Diagnostics

| Issue                  | Solution                                          |
|------------------------|---------------------------------------------------|
| No CAN data            | Check baud rate, termination resistors            |
| No analog signal       | Verify sensor power/ground, check ADC connections |
| High knock false alarm | Check FFT windowing and thresholds                |
| System hang            | Ensure cooling, enable watchdog                   |

---

## 15. Appendices

### Appendix A: Sensor Table

| Name           | Type       | Range       | ADC/GPIO |
|----------------|------------|-------------|----------|
| Boost Pressure | Analog     | -1 to 3 bar | A0       |
| AFR            | Analog     | 10–20:1     | A1       |
| Knock Level    | Analog FFT | 0–5V        | A2       |
| RPM            | Digital    | 0–9000      | GPIO18   |

### Appendix B: Directory Layout

```
/configs/       → YAML configuration files  
/models/        → TensorFlow Lite model files  
/logs/          → Sensor data logs  
/dashboard/     → Web dashboard frontend  
/docs/          → Internal documentation  
/tests/         → Unit and integration tests
```

---

**End of Document**
