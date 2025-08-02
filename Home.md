# 2JZ-GTE Predictive Monitoring System  
## Project Car Setup Guide (For Non-Professionals)

A step-by-step guide for DIY car enthusiasts and tuners to install and use the 2JZ-GTE Predictive Monitoring System using a Raspberry Pi.

---

## 1. Hardware You Need

- Toyota 2JZ-GTE engine (any generation)  
- Raspberry Pi 4 (4GB or higher recommended)  
- PiCAN2 board (CAN interface for Raspberry Pi)  
- 32GB microSD card  
- Wideband O₂ sensor (e.g., AEM UEGO)  
- Boost pressure sensor (0–5V or CAN)  
- Knock sensor (optional but recommended)  
- 12V to 5V converter (for in-car power)  
- Breadboard wires / jumper cables  
- Laptop or monitor, keyboard (for initial setup)  

---

## 2. Software You Need

- Raspberry Pi OS Lite (64-bit)  
- Python 3.11  
- Git  
- Required Python libraries (installed later)  
- This GitHub repository: [2JZ-GTE-Predictive-Monitoring-System](https://github.com/MykeHaunt/2JZ-GTE-Predictive-Monitoring-System)  

---

## 3. Set Up the Raspberry Pi

1. Flash Raspberry Pi OS onto the microSD card.  
2. Boot the Raspberry Pi and connect to Wi-Fi or Ethernet.  
3. Open the Terminal and update the system:  
   ```bash
   sudo apt update && sudo apt upgrade
   ```  
4. Enable CAN interface via configuration:  
   ```bash
   sudo raspi-config
   ```  
   Navigate to *Interface Options* → Enable *SPI* and *CAN*.  
5. Reboot the Raspberry Pi to apply changes.  

---

## 4. Wire Your Sensors

- Connect CAN_H and CAN_L from PiCAN2 to your ECU’s CAN lines.  
- Wire analog sensors (boost pressure, air-fuel ratio) to GPIO pins or ADC modules.  
- The knock sensor may require an amplifier or filter circuit.  

**Note:** Use shielded cables for analog sensors to reduce electrical noise and improve signal quality.

---

## 5. Install the Software

1. Clone the repository:  
   ```bash
   git clone https://github.com/MykeHaunt/2JZ-GTE-Predictive-Monitoring-System.git
   ```  
2. Navigate into the project directory:  
   ```bash
   cd 2JZ-GTE-Predictive-Monitoring-System
   ```  
3. Set up the Python virtual environment:  
   ```bash
   python3.11 -m venv venv
   source venv/bin/activate
   ```  
4. Install required Python libraries:  
   ```bash
   pip install -r requirements.txt
   ```  

---

## 6. Configure Your Sensors

Edit the `config.yaml` file:  
```bash
nano config.yaml
```  

Example configuration snippet:

```yaml
sensors:
  can0:
    bitrate: 500000
    pids:
      - id: 0x0C
        name: rpm
      - id: 0x05
        name: coolant_temp
  analog:
    - channel: A0
      name: boost
      scale: 2.0
    - channel: A1
      name: afr
      scale: 14.7
```

Set sensor thresholds and sampling rates as per your requirements.

---

## 7. Start Monitoring

Run the monitoring program with the configured settings:  
```bash
python monitor.py --config config.yaml
```  

This will start logging live sensor data and detecting anomalies in real time.

---

## 8. Dashboard Visualization

Launch the dashboard server:  
```bash
python dashboard.py
```  

Access the dashboard in your web browser at:  
- Local machine: [http://localhost:8080](http://localhost:8080)  
- From another device on the same network: `http://<your-pi-ip>:8080`

---

## 9. Simulation Mode (Testing)

To test the system without connecting to the car hardware:  
```bash
python simulate.py --log logs/sample_run.csv
```  

This mode is useful for experimenting before live deployment.

---

## 10. Troubleshooting

- **CAN not working?**  
  - Verify wiring correctness.  
  - Confirm ECU supports CAN protocol.  
  - Ensure baud rate matches the `config.yaml` setting.

- **No sensor readings?**  
  - Check analog sensor connections.  
  - Use a multimeter to verify sensor voltages.

- **Dashboard not accessible?**  
  - Ensure Python scripts are running without errors.  
  - Confirm port 8080 is not blocked by firewall or other processes.

---

## 11. What Next?

- Tune your detection thresholds for optimal performance.  
- Train a custom machine learning model with your data.  
- Add additional sensors to enhance monitoring coverage.  
- Share your logs and contribute improvements to the community.

---

## 12. Join the Community

GitHub Repository:  
[https://github.com/MykeHaunt/2JZ-GTE-Predictive-Monitoring-System](https://github.com/MykeHaunt/2JZ-GTE-Predictive-Monitoring-System)

Submit issues, pull requests, ideas, and obtain feedback from fellow developers and enthusiasts.

---

# Thank You & Good Luck with Your Project Car!