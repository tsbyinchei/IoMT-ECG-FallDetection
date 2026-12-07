<div align="center">

**🌐 Language / Ngôn ngữ / 语言:** **English** | [Tiếng Việt](README.vi.md) | [简体中文](README.zh-CN.md)

</div>

# 🫀 Design of an IoT System for Remote ECG, Body Temperature Monitoring, and Fall Detection for the Elderly at Home
### Dual-MCU IoMT Wearable System: Remote Monitoring of ECG, Body Temperature & Fall Detection for the Elderly at Home

[![Platform](https://img.shields.io/badge/Platform-ESP32%20%7C%20ESP32--C3-blue.svg)](https://www.espressif.com/)
[![Language](https://img.shields.io/badge/Language-C%2B%2B%20%7C%20MATLAB-orange.svg)](https://mathworks.com/)
[![Protocol](https://img.shields.io/badge/Protocols-Wi--Fi%20UDP%20%7C%20MQTT%20%7C%20Serial-green.svg)]()
[![Standard](https://img.shields.io/badge/Standard-ITU--T%20Y.2060%20IoMT-purple.svg)]()
[![Algorithm](https://img.shields.io/badge/Algorithm-Pan--Tompkins%20QRS-red.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 📌 1. SYSTEM OVERVIEW

This system is designed for the project **"Design of an IoT System for Remote ECG, Body Temperature Monitoring, and Fall Detection for the Elderly at Home"**, combining an **Internet of Medical Things (IoMT)** architecture with **Biomedical Signal Processing (BDSP)**:

* **Wearable Sensor Node:** Built around a compact **ESP32-C3 SuperMini (RISC-V 80MHz power-optimized)** worn on the patient's chest. It samples ECG at **250 Hz (4ms period)** via an **AD8232** analog front-end, reads 3-axis acceleration from an **MPU-6050** to compute the Signal Magnitude Vector $SMV = \sqrt{a_x^2 + a_y^2 + a_z^2}$, and monitors skin temperature via a **DS18B20** sensor.
* **Wireless Framing & Transport:** Sensor data is packed into **25 ECG samples per 100ms** inside a 62-byte binary `packed struct` (protected by CRC-16-CCITT) and transmitted wirelessly over a local **Wi-Fi UDP Socket** to the Gateway with ultra-low latency ($< 5\text{ms}$).
* **Home Edge Gateway:** Powered by an **ESP32 Dev Module (Dual-core Xtensa)** placed at home, hosting a dedicated SoftAP network, running real-time R-peak extraction (Edge BPM), displaying 4 clinical pages on a **1.3" OLED SH1106** screen (cycled via the BOOT button), and driving an **Active Buzzer** for fall and leads-off alarms.
* **Advanced Signal Processing on MATLAB (BDSP Center):** Implements the full **Pan-Tompkins** algorithm (5–15Hz IIR bandpass filter $\to$ 5-point derivative $\to$ squaring $\to$ Moving Window Integration MWI $\to$ dual adaptive thresholds with a 380ms physiological refractory period), Median Filter for EMG artifact rejection, Heart Rate Variability (HRV) analysis (Poincaré Plot, RMSSD, SD1, SD2), a 3-phase fall dynamics model, and automated standardized clinical record export (`.mat`).

---

## 🏛️ 2. SYSTEM ARCHITECTURE

The system supports two flexible operating modes:

### 🔹 Mode 1: Direct Local Demo (Offline)
Operates independently without Internet or an external router, ideal for quick laboratory testing or live classroom demonstrations.

```
       [ AD8232 ] (ECG - GPIO 1)
       [ DS18B20 ] (Temp - GPIO 4)  
       [ MPU-6050 ] (IMU - GPIO 6, 7)
                  | (Signal wires)
                  v
       +----------------------+
       |  NODE: ESP32-C3      | (IP: 192.168.4.2)
       |  250Hz Sampling (4ms)|
       +----------------------+
                  |
                  | Wi-Fi UDP Socket (Port 4210)
                  | (Connected to AP: BIOMED_GW)
                  v
       +----------------------+
       |  GATEWAY: ESP32      | (IP: 192.168.4.1 - SoftAP)
       |  - UDP Unpacking     |
       |  - Edge BPM & Filter |
       +----------+-----------+
                  |
        +---------+---------+
        |                   |
        v                   v
+---------------+   +---------------+
| OLED SH1106   |   | ACTIVE BUZZER | (Fall & Leads-Off Alarm)
| (I2C 128x64)  |   | (GPIO 23)     |
+---------------+   +---------------+
        |
        | UART USB Serial (115200 Baud)
        v
+------------------------------------+
| MATLAB PROCESSING STATION (OFFLINE)|
| - Parses $DATA serial stream       |
| - Pan-Tompkins R-Peak Detection    |
| - 2.5g Fall Impact Detection       |
| - Exports ECG_Patient_Record.mat   |
+------------------------------------+
```

---

### 🔹 Mode 2: ITU-T Rec. Y.2060 IoMT Cloud Architecture (Server / Cloud)
```
+===================================================================================+
| 4. APPLICATION LAYER                                                              |
|    - Web Dashboard PWA: IoMT Telehealth Monitor (https://iomt.tsbyin.dev)         |
|    - Broker Console: EMQX Console Dashboard                                       |
|    - Instant Emergency Alerts: Telegram Bot (@your_telegram_bot) & Zalo Bot       |
|    - Deep Analytics: MATLAB Biomedical Signal Processing Toolbox                  |
+===================================================================================+
                                      ▲
                                      │ WSS / HTTPS (Port 443 - Cloudflare Tunnel)
+===================================================================================+
| 3. SERVICE & APPLICATION SUPPORT LAYER                                            |
|    - Infrastructure: Personal Ubuntu Server managed via 1Panel (192.168.1.36)    |
|    - MQTT Broker: EMQX (WebSocket Port 8083 -> Domain: wss://mqtt.tsbyin.io.vn/mqtt)|
|    - Data Bridge: tools/mqtt_to_influxdb.py (Docker Bridge Network)               |
|    - Time-Series DB: InfluxDB v2 (250Hz ECG, Temp, SMV, 60s Fall Replay)          |
|    - Security & TLS: Cloudflare Zero Trust SSL/TLS 1.3 Tunnel                     |
+===================================================================================+
                                      ▲
                                      │ MQTT WSS / TCP (Wi-Fi / 4G Hotspot)
+===================================================================================+
| 2. NETWORK LAYER                                                                  |
|    - Gateway: ESP32-WROOM-32 (Dual AP + STA Wi-Fi Mode)                           |
|      + AP Mode: BIOMED_GW (Local UDP communication 192.168.4.1)                   |
|      + STA Mode: Streams telemetry to Cloud via wss://mqtt.tsbyin.io.vn/mqtt      |
|      + Underlying Client: Native multi-threaded FreeRTOS esp_mqtt_client          |
|    - Local Protocol: Wi-Fi UDP Socket (Port 4210, 62 bytes/packet)                |
+===================================================================================+
                                      ▲
                                      │ UDP Packets (25 samples/packet @ 250Hz)
+===================================================================================+
| 1. DEVICE LAYER                                                                   |
|    - Acquisition Node: ESP32-C3 SuperMini (Hardware/micros 4ms sampling)          |
|    - Biomedical Sensors:                                                          |
|      + AD8232: Analog ECG Front-End (12-bit ADC)                                  |
|      + DS18B20: Skin Temperature (1-Wire Protocol)                                |
|      + MPU-6050: 3-Axis Accelerometer Fall Detection (I2C Standard 100kHz)        |
|    - Actuators & Display:                                                         |
|      + OLED SH1106: 4-page Clinical UI (with Cloud WSS status)                    |
|      + Active Buzzer: High-decibel audible alarm                                  |
+===================================================================================+
```

---

## 🔌 3. HARDWARE PINOUT MAPPING

### 📌 Unit 1: Wearable Sensor Node (ESP32-C3 SuperMini)

| Sensor Module | Sensor Pin | ESP32-C3 SuperMini Pin | Technical Notes |
| :--- | :--- | :--- | :--- |
| **Common Power** | VCC / 3.3V | **3.3** | Regulated 3.3V from onboard LDO |
| **Common Ground** | GND | **G (GND)** | Shared ground for all sensors |
| **AD8232 (ECG)** | OUTPUT | **GPIO 1 (A1)** | Analog ECG signal (12-bit ADC: 0–4095) |
| | SDN | **3.3** | Pulled HIGH to enable the IC |
| | LO- | **GPIO 2** | Negative electrode leads-off detection |
| | LO+ | **GPIO 3** | Positive electrode leads-off detection |
| **DS18B20 (Temp)** | DATA | **GPIO 4** | 1-Wire bus (with $4.7\text{k}\Omega$ pull-up resistor to 3.3V) |
| **MPU-6050 (IMU)** | SDA | **GPIO 6** | $I^2C$ Data line (100kHz) |
| | SCL | **GPIO 7** | $I^2C$ Clock line |

> ⚠️ **ESP32-C3 SuperMini Pin Note:** Pin `1 (A1)` is located on the **right column, 2nd pin from the bottom** (directly above GPIO 0).

---

### 📌 Unit 2: Central Edge Gateway (ESP32 Dev Module)

| Peripheral | Peripheral Pin | ESP32 Gateway Pin | Function |
| :--- | :--- | :--- | :--- |
| **Power & Ground** | VCC / GND | **3.3V / GND** | Board power supply |
| **OLED SH1106 1.3"** | SDA | **GPIO 21** | Default $I^2C$ Data |
| | SCL | **GPIO 22** | Default $I^2C$ Clock |
| **Active Buzzer** | Positive (+) | **GPIO 23** | Triggers alarm buzzer ($V_{out} = 3.3\text{V}$) |
| | Negative (-) | **GND** | Buzzer ground |
| **BOOT Button** | Onboard | **GPIO 0** | Cycles through the 4 OLED clinical pages / silences alarm |

---

## 📦 4. DATA PACKET FRAME

Telemetry sent over Wi-Fi UDP Socket uses a 62-byte binary `packed struct` (with CRC-16 medical integrity verification):

```cpp
typedef struct __attribute__((packed)) struct_message {
  uint16_t ecgSamples[25];  // 50 bytes: 25 12-bit ECG samples (250Hz, 100ms window)
  float bodyTemp;           // 4 bytes: Body temperature (°C)
  float smv;                // 4 bytes: Signal Magnitude Vector acceleration (g)
  uint8_t leadsOff;         // 1 byte: 1 = Leads Off | 0 = Normal Contact
  uint8_t fallDetected;     // 1 byte: 1 = Fall Confirmed | 0 = Normal
  uint16_t crc16;           // 2 bytes: CRC-16-CCITT packet integrity checksum
} struct_message;           // Total size: Exactly 62 bytes
```

Serial frame format streamed to MATLAB:
```
$DATA,<Temp>,<SMV>,<LeadsOff>,<FallDetected>,<EdgeBPM>,<ECG_0>,...,<ECG_24>\n
```

---

## 🔬 5. SIGNAL PROCESSING ALGORITHMS

### 1. Pan-Tompkins R-Peak Detection (QRS Detection)
* **Bandpass Filter (5–15Hz):** Removes respiratory baseline wander ($< 0.5\text{Hz}$), 50Hz AC mains hum, and EMG muscle noise ($> 30\text{Hz}$). Preserves filter state vector `z_bp` in MATLAB to eliminate transient edge ringing across 25-sample blocks.
* **Five-Point Derivative:** Emphasizes the steep slope of the QRS complex:
  $$y[n] = \frac{1}{8T} \left( 2x[n] + x[n-1] - x[n-3] - 2x[n-4] \right)$$
* **Squaring Function:** Nonlinearly amplifies QRS energy and makes all values positive: $y[n] = (x[n])^2$.
* **Moving Window Integrator (MWI):** 150ms (38-sample) integration window extracting total QRS complex energy.
* **Physiological Refractory Period:** Locks peak detection for **380ms** (95 samples @ 250Hz) after each R-peak, preventing 100% of T-wave oversensing.
* **RR Median Filter:** Computes BPM from the median of valid RR intervals ($0.4\text{s} \le RR \le 1.4\text{s}$), rejecting premature beats and sudden motion artifacts.

### 2. 3-Phase Dynamic Fall Detection Algorithm
* **Signal Magnitude Vector (SMV):**
  $$SMV = \sqrt{a_x^2 + a_y^2 + a_z^2}$$
* **3-Phase Biomechanical Model:**
  1. *Free-fall Phase:* $SMV < 0.6g$ lasting $100 - 250\text{ms}$.
  2. *Impact Phase:* Floor impact spike exceeding $SMV \ge 2.5g$ (2-stage Gateway verification uses $2.8g$).
  3. *Post-fall Inactivity & Orientation Change:* Body remains motionless $\ge 2\text{s}$ ($\sigma(SMV) < 0.15g$) with trunk tilt angle $> 60^\circ$ relative to upright posture (2-stage verification uses $Tilt \ge 40^\circ$ and $Gyro < 45^\circ/\text{s}$).

---

## 🖥️ 6. 4-PAGE OLED INTERFACE (OLED MULTI-PAGE UI)

Press the **BOOT (GPIO 0)** button on the ESP32 Gateway to cycle sequentially through 4 screens:

* **Page 1 (ECG Realtime Wave):** Real-time ECG waveform with Dynamic Auto-ranging, live BPM readout, and `[LEAD OFF]` indicator.
* **Page 2 (Clinical Vitals):** Clinical summary panel (Heart Rate, Skin Temperature, Fever/Bradycardia alerts).
* **Page 3 (Motion & Fall Monitor):** Visual SMV acceleration bar and cumulative fall counter.
* **Page 4 (IoMT System Stats):** Received UDP packet count, SoftAP IP address, and Node connection status.
* **Emergency Popup:** Upon fall detection, a flashing **`! FALL DETECTED !`** overlay overrides all pages alongside a high-frequency buzzer alarm.

---

## 🌐 7. WEB PWA & TELEHEALTH DASHBOARD

Live medical-grade PWA dashboard available at: **[https://iomt.tsbyin.dev](https://iomt.tsbyin.dev)**

* **60 FPS ECG Oscilloscope:** Smooth medical phosphor sweep rendering with leading laser cursor and Dynamic Auto-Gain envelope.
* **Clinical Telemetry HUD Strip:** Integrates the synchronous `#heartPulse` LED, clinical `#tempNeedle` ribbon, and dual-zone `#smvGauge` with a $2.5g$ fall threshold marker.
* **Mobile Drawer System:** Seamlessly adapts between a desktop horizontal action bar and a mobile slide-over drawer ($\le 1024\text{px}$) with strict Stacking Context isolation (`z-index: 100000 / 100001 / 99990`).
* **Adaptive Resize Sync:** Automatically resets drawer state when resizing from mobile to desktop and resizes the Canvas via `requestAnimationFrame`.
* **InfluxDB 60s Fall Event Replay:** Fetches and replays 60-second fall event recordings (30s pre-fall + 30s post-fall) at $250\text{ Hz}$.
* **Remote Mute:** Sends MQTT commands to `biomed/gateway/cmd` to silence the ESP32 Gateway buzzer remotely.
* **PWA Installable (v1.9):** Supports Add to Home Screen and offline caching via Service Worker `sw.js`.

---

## 🚀 8. STEP-BY-STEP SETUP & DEPLOYMENT

### Step 1: Flash the Sensor Node (ESP32-C3)
1. Open Arduino IDE and connect the ESP32-C3 via USB.
2. Select Board: **ESP32C3 Dev Module** (or ESP32-C3 SuperMini).
3. Under Tools, set `USB CDC On Boot: Enabled`.
4. Open [ESP32C3 Example/ESP32C3 Example.ino](ESP32C3%20Example/ESP32C3%20Example.ino) (or local `ESP32C3/ESP32C3.ino` on the dev machine) and click **Upload**.

### Step 2: Flash the Central Gateway (ESP32)
1. Open [ESP32 Example/ESP32 Example.ino](ESP32%20Example/ESP32%20Example.ino) (or configure `secrets.h` from [ESP32 Example/secrets_example.h](ESP32%20Example/secrets_example.h)):
   ```c
   #define SECRET_ROUTER_SSID "Your_WiFi_SSID"
   #define SECRET_ROUTER_PASS "Your_WiFi_Password"
   #define SECRET_MQTT_URI    "wss://mqtt.tsbyin.io.vn/mqtt"
   #define SECRET_MQTT_USER   "YOUR_MQTT_USERNAME"
   #define SECRET_MQTT_PASS   "YOUR_MQTT_PASSWORD"
   #define TELEGRAM_BOT_TOKEN "Your_Telegram_Bot_Token"
   #define TELEGRAM_CHAT_ID   "Your_Telegram_Chat_ID"
   #define ZALO_BOT_TOKEN     "Your_Zalo_Bot_Token"
   #define ZALO_CHAT_ID       "Your_Zalo_Chat_ID"
   ```
2. Connect the ESP32 Gateway to a COM port (e.g., COM10).
3. Select Board: **ESP32 Dev Module** and install the `U8g2` library (`esp_mqtt_client` is built into ESP32 Core).
4. Click **Upload**. Once booted, the OLED turns on, broadcasts `BIOMED_GW`, connects to the Wi-Fi Router, syncs WSS via Cloudflare Tunnel, and sends synchronized Telegram & Zalo alerts on fall/heart anomalies.

### Step 3: Run MATLAB Monitoring & Experimental Analysis
1. Create `MATLAB/config_private.m` from [MATLAB/config_example.m](MATLAB/config_example.m).
2. **Mode 1 (USB COM Port):** Close Arduino Serial Monitor, open MATLAB, and run:
   ```matlab
   run('MATLAB/matlab_serial_ecg_processor.m')
   ```
3. **Mode 2 (Wireless Cloud MQTT):**
   ```matlab
   run('MATLAB/matlab_mqtt_ecg_processor.m')
   ```
4. Click the red **"STOP & EXPORT .MAT"** button to save `ECG_Patient_Record.mat`.
5. Run the clinical analysis script:
   ```matlab
   run('MATLAB/analyze_patient_record.m')
   ```
   MATLAB automatically computes HRV metrics (SDNN, RMSSD, SD1/SD2) and **exports 4 publication-grade 300 DPI figures** into `MATLAB/figures/`.

### Step 4: Run InfluxDB Bridge & Open Web Dashboard
1. Start the MQTT-to-InfluxDB time-series bridge:
   ```bash
   python tools/mqtt_to_influxdb.py
   # or via Docker:
   docker compose -f tools/docker/docker-compose-bridge.yml up -d
   ```
2. Open **[https://iomt.tsbyin.dev](https://iomt.tsbyin.dev)** in your browser to monitor the live 60 FPS ECG stream and clinical alerts.

---

## 📑 DOCUMENTATION DIRECTORY

> 💡 **Explore in-depth documentation:** Click the links below to view technical specifications, algorithms, and report templates:

| Document | Category | Main Contents | Direct Link |
| :--- | :--- | :--- | :--- |
| 📋 **PEC.md** | **Technical & Clinical Spec** | ITU-T Y.2060, ANSI/AAMI EC13 standards, ADC/Fs specs, UDP/MQTT protocols, Li-Po power budget. | 👉 **[View PEC.md](PEC.md)** |
| 📖 **SYSTEM_ARCHITECTURE.md** | **System Architecture** | Complete architectural specification for the remote elderly ECG, temperature, and fall monitoring IoT system. | 👉 **[View SYSTEM_ARCHITECTURE.md](SYSTEM_ARCHITECTURE.md)** |
| 📐 **ALGORITHM.md** | **Math & Algorithms** | Pan-Tompkins 1985 derivation (Z-transform, derivative, squaring, MWI) & 3-phase fall verification dynamics. | 👉 **[View ALGORITHM.md](ALGORITHM.md)** |
| 📖 **REPORT_GUIDE.md** | **Course Report Outline** | Standardized 6-chapter outline for a 25–30 page IoT & Biomedical Signal Processing report. | 👉 **[View REPORT_GUIDE.md](REPORT_GUIDE.md)** |
| 📜 **LICENSE** | **License** | MIT Open-Source License (free to use, modify, and distribute). | 👉 **[View MIT License](LICENSE)** |
| 🛡️ **SECURITY.md** | **Security & Safety** | IEC 60601-1 biomedical electrical safety, battery isolation, and Cloudflare Tunnel MQTT security. | 👉 **[View SECURITY.md](SECURITY.md)** |
| 🤝 **CONTRIBUTING.md** | **Contributing Guide** | Arduino firmware conventions, MATLAB DSP standards, and Pull Request workflow. | 👉 **[View CONTRIBUTING.md](CONTRIBUTING.md)** |
| 📜 **CODE_OF_CONDUCT.md** | **Code of Conduct** | Contributor Covenant v2.1 guidelines for the research community. | 👉 **[View CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)** |
| 💻 **ESP32C3 Example** | **Sensor Node Firmware** | 250Hz ECG sampling, MPU-6050 SMV, DS18B20 1-Wire, 62-byte UDP (CRC-16), 80MHz power optimization. | 👉 **[View ESP32-C3 Code](ESP32C3%20Example/ESP32C3%20Example.ino)** |
| 📟 **ESP32 Example** | **Gateway Firmware** | SoftAP UDP Server, 4-page OLED UI, BOOT page switcher, GPIO 23 Buzzer, Edge BPM & Telegram/Zalo alerts. | 👉 **[View Gateway Code](ESP32%20Example/ESP32%20Example.ino)** |
| 📊 **MATLAB Scripts** | **Signal Processing Station** | Real-time Pan-Tompkins with red R-peak markers, Median filter, `.mat` export, and HRV analysis. | 👉 **[View MATLAB Folder](MATLAB/)** |
| 🌐 **Web Dashboard** | **Realtime Web Monitor** | PWA v1.9 60 FPS oscilloscope, Telemetry HUD, InfluxDB 60s Replay & Web Audio siren ([https://iomt.tsbyin.dev](https://iomt.tsbyin.dev)). | 👉 **[View Web Dashboard](web/)** |

---

## 👥 AUTHOR & COPYRIGHT
* **Author / Researcher:** **TsByinChei**
* **GitHub:** [@tsbyinchei](https://github.com/tsbyinchei)
* **Contact Email:** [contact@tsbyin.dev](mailto:contact@tsbyin.dev) • [tsbyinchei@gmail.com](mailto:tsbyinchei@gmail.com)
* **Project:** Design of an IoT System for Remote ECG, Body Temperature Monitoring, and Fall Detection for the Elderly at Home.
* **Course:** IoT System Design & Biomedical Signal Processing (BDSP).
* **License:** All source code and documentation are released under the **[MIT License](LICENSE)** (Copyright © 2026 TsByinChei).

---

## 📚 ACKNOWLEDGEMENTS & REFERENCES
1. **Pan-Tompkins QRS Detection Algorithm:**
   * J. Pan and W. J. Tompkins, *"A Real-Time QRS Detection Algorithm,"* IEEE Transactions on Biomedical Engineering, vol. BME-32, no. 3, pp. 230-236, 1985.
2. **Fall Detection & MPU-6050 Tilt Verification:**
   * Referenced tilt angle and post-fall gyroscope immobility verification architecture from: [Circuit-Digest/Elderly-Fall-Detection-System](https://github.com/Circuit-Digest/Elderly-Fall-Detection-System).
3. **IoMT Network & Medical Standards:**
   * ITU-T Recommendation Y.2060, *"Overview of the Internet of Things,"* International Telecommunication Union.
   * ANSI/AAMI EC13:2002, *"Cardiac monitors, heart rate meters, and alarms,"* Association for the Advancement of Medical Instrumentation.
