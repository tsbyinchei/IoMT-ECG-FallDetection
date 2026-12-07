# 📋 Technical Specifications & Clinical Standards (PEC)
## Project: "Design of an IoT System for Remote ECG, Body Temperature Monitoring, and Fall Detection for the Elderly at Home"
**Author:** TsByinChei ([@tsbyinchei](https://github.com/tsbyinchei)) • [contact@tsbyin.dev](mailto:contact@tsbyin.dev)  
**Topic:** Design of an IoT System for Remote ECG, Body Temperature Monitoring, and Fall Detection for the Elderly at Home  
**Applicable Standards:** ITU-T Rec. Y.2060 (IoT), ANSI/AAMI EC13 (ECG Standard), IEC 60601-2-47  

---

## 🎯 1. PROJECT OBJECTIVES

### 1.1. Engineering Goals
1. **Compact Wearable Node Design:** Integrate ECG acquisition (AD8232), a 3-axis accelerometer/gyroscope (MPU-6050), and a skin temperature sensor (DS18B20) on an ESP32-C3 SuperMini with total current draw $< 150\text{mA}$.
2. **Precise Real-Time Sampling:** Achieve medical-grade ECG sampling frequency at **$250\text{ Hz} \pm 0.5\%$** (fixed $4.0\text{ ms}$ period via hardware timer / non-blocking `micros()`).
3. **Low-Latency Transmission:** Pack 25 samples ($100\text{ ms}$ window) into a local Wi-Fi UDP Socket frame with transmission latency $< 5\text{ ms}$ and packet loss $< 0.1\%$.
4. **Edge Computing Tier:** The ESP32 Gateway computes real-time heart rate (Edge BPM), renders 4 clinical pages on an OLED SH1106 display, and triggers local audible alarms within $< 200\text{ ms}$ upon emergency events.

### 1.2. Biomedical & Clinical Goals
1. **Accurate R-Peak Extraction:** Achieve Sensitivity ($Se$) and Specificity ($Sp$) $> 95\%$ for QRS complex detection using the Pan-Tompkins algorithm on experimental recordings.
2. **EMG Noise & Baseline Wander Rejection:** Completely suppress respiratory baseline drift ($< 0.5\text{Hz}$), 50Hz AC mains interference, and EMG muscle artifacts ($> 30\text{Hz}$).
3. **Reliable Fall Detection:** Accurately detect fall impacts ($SMV \ge 2.5g$) combined with post-fall immobility verification to minimize false alarms caused by sitting down quickly or dropping onto a bed.

---

## ⚙️ 2. DETAILED TECHNICAL SPECIFICATIONS

| Technical Parameter | Design Requirement | Nominal Configuration / Solution | Applicable Standard |
| :--- | :--- | :--- | :--- |
| **Node Microcontroller** | Compact, Wi-Fi & hardware timers | ESP32-C3 SuperMini (RISC-V 160MHz / 80MHz) | Embedded IoT Standard |
| **Gateway Microcontroller** | Multi-core, parallel SoftAP & MQTT | ESP32-WROOM-32 (Dual-core 240MHz) | Multi-threaded FreeRTOS |
| **ECG Sampling Rate ($F_s$)** | $250\text{ Hz}$ ($4.0\text{ ms}$/sample) | High-precision `micros()` differential timing | ANSI/AAMI EC13 |
| **ADC Resolution** | $\ge 10\text{-bit}$ | $12\text{-bit}$ (0 – 4095 quantization levels) | Internal SAR ADC (ADC1) |
| **Physiological Voltage Range** | $0\text{V} - 3.3\text{V}$ ($V_{REF} \approx 1.65\text{V}$) | AD8232 differential instrumentation amp | Analog Front-End Standard |
| **ECG Digital Filter Bandwidth** | $5\text{ Hz} - 15\text{ Hz}$ (Bandpass) | 2nd-order IIR Butterworth bandpass | Baseline wander rejection |
| **Physiological Refractory Period**| $300\text{ms} - 400\text{ms}$ | $380\text{ms}$ (95 samples @ 250Hz) | Pan-Tompkins 1985 Standard |
| **MPU-6050 Accel Range** | $\pm 8g$ (captures full impact peak) | `AFS_SEL = 2` ($\pm 8g$, 4096 LSB/g) | I2C Bus 400kHz |
| **MPU-6050 Polling Rate** | $\ge 100\text{ Hz}$ | $125\text{ Hz}$ ($8.0\text{ ms}$, synced every 2 ECG samples) | Captures floor impact impulse |
| **Fall Detection Algorithm** | 2-Stage Verification | Stage 1: $SMV \ge 2.8g$<br/>Stage 2: $Tilt \ge 40^\circ$ & $Gyro < 45^\circ/\text{s}$ | ADL false-alarm rejection |
| **Fall Verification Window** | $2.0\text{s} - 3.0\text{s}$ | $2.5\text{ seconds}$ immobility verification window | Elderly fall biomechanics |
| **DS18B20 Temp Range** | $+15^\circ\text{C}$ to $+50^\circ\text{C}$ | 12-bit digital sensor (800ms non-blocking FSM) | 1-Wire Protocol (CRC8) |
| **Standard UDP Frame** | IEC 62304 / ISO 13485 aligned | 62-byte Packed Struct (+CRC-16) | Application-layer integrity |
| **Local Transmission Latency** | $< 10\text{ ms}$ | Point-to-point Wi-Fi UDP Socket | Real-time ($< 5\text{ms}$) |

---

## 📡 3. COMMUNICATION PROTOCOL SPECIFICATIONS

### 3.1. Layer 1 Protocol: Wi-Fi UDP Socket (Node $\to$ Gateway)
* **Wi-Fi Mode:** SoftAP on Gateway (`BIOMED_GW`), ESP32-C3 Node connects in Station (STA) mode with static IP:
  * Gateway IP: `192.168.4.1`
  * Node C3 IP: `192.168.4.2`
  * Subnet Mask: `255.255.255.0`
  * UDP Port: `4210`
* **Standardized Binary Packet Frame (62 Bytes with CRC-16):**
  Implemented identically on both Node C3 and Gateway, appending a `crc16` field (2 bytes, CRC-16-CCITT polynomial `0x1021`) at the end of the struct for **End-to-End Application Integrity Check** aligned with medical software standards IEC 62304 / ISO 13485:

| Field | Data Type | Size | Description |
| :--- | :--- | :--- | :--- |
| `ecgSamples[25]` | `uint16_t` | 50 Bytes | 25 consecutive 12-bit ECG samples ($4\text{ms} \times 25 = 100\text{ms}$) |
| `bodyTemp` | `float` | 4 Bytes | Skin surface temperature (°C, IEEE 754) |
| `smv` | `float` | 4 Bytes | Peak Signal Magnitude Vector acceleration ($g$) |
| `leadsOff` | `uint8_t` | 1 Byte | Smart Leads-off status ($0$: Good contact, $1$: Detached) |
| `fallDetected` | `uint8_t` | 1 Byte | 2-stage fall confirmation flag ($0$: Normal, $1$: Fall) |
| `crc16` | `uint16_t` | 2 Bytes | CRC-16-CCITT checksum (Poly `0x1021`, Init `0xFFFF`) |
| **TOTAL** | | **62 Bytes** | Fixed binary frame sent atomically via `udp.write()` |

> [!NOTE]
> The initial prototype frame was 60 bytes (without `crc16`). Upgrading to 62 bytes at the application layer catches 100% of RAM/DMA corruption and socket buffer truncation before feeding data into the DSP pipeline, with negligible compute overhead ($< 1.8\mu\text{s}$).

### 3.2. Layer 2 Protocol: USB Serial Streaming (Gateway $\to$ MATLAB)
* **Baudrate:** `115200 bps`, 8-N-1.
* **ASCII Message Syntax:**
  ```text
  $DATA,<Temp>,<SMV>,<LeadsOff>,<FallDetected>,<EdgeBPM>,<S0>,<S1>,...,<S24>\n
  ```

### 3.3. Layer 3 Protocol: Cloudflare Tunnel MQTT WSS Stream (Gateway $\to$ Cloud Broker)
* **Broker Architecture:** EMQX v5 deployed on Ubuntu Server via 1Panel (internal IP `192.168.1.x`, WebSocket port `8083`).
* **Global Routing:** Cloudflare Zero Trust Tunnel forwards SSL/TLS traffic securely via Public Hostname:
  * **WSS URI:** `wss://mqtt.tsbyin.io.vn/mqtt` (Port 443 WSS)
  * **ESP32 Client:** `esp_mqtt_client` library (FreeRTOS Native Task).
  * **Authentication:** Password-based Authentication (configured on your EMQX Broker).
* **Telemetry Topic:** `biomed/patient/data` (Published every 100ms)
* **Emergency Alert Topic:** `biomed/patient/alert` (Published immediately upon fall detection)
* **JSON Payload Format:**
  ```json
  {
    "temp": 32.5,
    "smv": 1.02,
    "leadsOff": 0,
    "fall": 0,
    "bpm": 82,
    "ecg": [2580, 2605, 3350, 2710, 2590, ...]
  }
  ```

### 3.4. Layer 4 Protocol: Multi-Channel Instant Alerts (Telegram & Zalo Bot API)
* **Telegram Bot Channel:**
  * **Endpoint:** `https://api.telegram.org/bot<TOKEN>/sendMessage`
  * **Bot Handle:** `@your_telegram_bot`
* **Zalo Bot Platform Channel:**
  * **Endpoint:** `https://bot-api.zaloplatforms.com/bot<TOKEN>/sendMessage`
  * **Bot Name:** `Bot IoMT Assistant`
* **Trigger Mechanism:** Synchronous/queued HTTPS GET requests via `WiFiClientSecure` (with TLS ACK buffer drain and 200ms mbedTLS heap cooldown) whenever `fallDetected` transitions $0 \to 1$, heart rate anomalies persist $> 5\text{s}$, or on the 30-minute periodic report schedule.
* **Alert Payload:** Includes impact SMV ($g$), current Heart Rate (BPM), Skin Temperature ($^\circ\text{C}$), and IoMT Gateway identifier.

## 🏥 4. CLINICAL STANDARDS & V&V CRITERIA

### 4.1. Clinical Heart Rate Standards (AHA Standard)
* **Normal Resting Range:** $60 - 100\text{ BPM}$.
* **Bradycardia Alert:** $< 50\text{ BPM}$ (Double-beep buzzer alarm).
* **Tachycardia Alert:** $> 105\text{ BPM}$ (persisting $> 5\text{s}$, double-beep buzzer alarm).

### 4.2. Clinical Body Temperature Standards
* **Skin Surface Temperature:** $31.5^\circ\text{C} - 34.5^\circ\text{C}$ (at $28^\circ\text{C}$ ambient room temperature).
* **Estimated Core Temperature:** Skin temperature $+ 3.0^\circ\text{C} \approx 36.5^\circ\text{C} - 37.0^\circ\text{C}$.

### 4.3. Heart Rate Variability (HRV Analysis Metrics)
* **RMSSD (Root Mean Square of Successive Differences):** Quantifies cardiac parasympathetic activity across RR intervals.
* **Poincaré Plot:**
  * $SD_1$: Short-term beat-to-beat variability.
  * $SD_2$: Long-term variability.
  * $SD_1 / SD_2$ Ratio: Autonomic nervous system balance index.

---

## 🔋 5. POWER ANALYSIS & BATTERY BUDGET

> 📝 **Hardware Status Note:** The power budget below is a **Power Design Estimate** for a commercial PCB + Li-Po battery version. In the current Proof of Concept (PoC) prototype stage, the device is assembled on a Breadboard and powered via **USB 5V** (mini power bank or adapter), with a measured average current draw of **$34.2\text{ mA}$** (intermittent UDP transmission mode).

### 5.1. Per-Component Current Consumption
* **Nominal Voltage:** $3.3\text{V}$ (or 1S Li-Po $3.7\text{V} - 4.2\text{V}$ via low-dropout ME6211 LDO regulator).
* **Component Breakdown (C3 Node):**
  * MPU-6050 (Continuous $125\text{ Hz}$ accelerometer mode): $\approx 3.8\text{ mA}$.
  * AD8232 (Biomedical AFE amplifier): $\approx 0.17\text{ mA}$.
  * DS18B20 (Periodic conversion, non-blocking FSM): $\approx 1.0\text{ mA}$.
  * ESP32-C3 ($160\text{ MHz}$ clock, continuous Wi-Fi TX every $100\text{ ms}$): $\approx 85\text{ mA}$.

### 5.2. Battery Runtime Comparison Across 2 Configurations

| Configuration | CPU Clock | Wi-Fi Mode | Avg Current ($I_{avg}$) | 1000mAh Li-Po Runtime |
| :--- | :---: | :---: | :---: | :---: |
| **Config 1 (Default)** | $160\text{ MHz}$ | Wi-Fi Active continuous | $\approx 90\text{ mA}$ | **$8.8 - 10.0\text{ hours}$** |
| **Config 2 (Optimized)** | **$80\text{ MHz}$** | **Modem-sleep + BT Off** | **$\approx 55\text{ mA}$** | **$\approx 14.5\text{ hours}$** |

* **Runtime Calculation Formula:**
  Applying a safe Li-Po discharge factor ($k_{safe} = 0.8$ to protect cells from dropping below $3.2\text{V}$):
  $$T_{life} = \frac{C_{batt} \times k_{safe}}{I_{avg}} = \frac{1000\text{ mAh} \times 0.8}{55\text{ mA}} \approx 14.55\text{ hours}$$
  * **Practical Significance:** $14.5\text{ hours}$ comfortably covers a full waking day for an elderly user (worn from 6:00 AM to 8:30 PM, placed on a magnetic charging dock overnight).
  * **Next-Gen Roadmap (BLE 5.0):** To extend battery life to multiple days ($> 3 - 5\text{ days}$), the physical radio layer can migrate from Wi-Fi to **Bluetooth Low Energy (BLE 5.0 Coded PHY)** with an average current draw of only $5 - 8\text{ mA}$.

---

## 🎯 6. SYSTEM ACCEPTANCE CRITERIA

To verify and accept the completed system, the following technical criteria must be met:

| Test Item | Technical Acceptance Criterion | Verification Method |
| :--- | :--- | :--- |
| **Sampling Period Stability** | ECG sampling rate at $250\text{ Hz} \pm 1\%$ ($4.0\text{ ms}$ period) | Measure `micros()` differential timing via Serial Monitor |
| **R-Peak Extraction Accuracy** | Pan-Tompkins accurately detects R-peaks without T-wave double-counting | Compare R-peak markers on MATLAB and OLED |
| **ECG Noise Filtering** | Eliminates respiratory baseline wander and 50Hz AC interference | Analyze IIR Biquad 50Hz Notch + Bandpass response |
| **Fall Detection Sensitivity** | Triggers alarm when $SMV \ge 2.8g$ and floor tilt $Tilt \ge 40^\circ$ | Simulate impact and verify 2.5s immobility latch |
| **False-Alarm Rejection** | Automatically cancels alert during normal movement ($Gyro \ge 45^\circ/\text{s}$) | Test ADL false-alarm suppression threshold |
| **Emergency Alert Latency** | Emergency notifications delivered to Telegram Bot & Zalo Bot within $< 1.0\text{s}$ | Log HTTP request timestamps on Gateway |
| **UDP Transport Reliability** | LwIP queue drained continuously, packet loss rate $< 0.5\%$ | `while (udp.parsePacket() > 0)` loop on Gateway |
