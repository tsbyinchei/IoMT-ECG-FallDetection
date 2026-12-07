# 🏗️ IoMT SYSTEM TECHNICAL ARCHITECTURE SPECIFICATION
## DESIGN OF AN IoT SYSTEM FOR REMOTE MONITORING OF ECG, BODY TEMPERATURE AND FALL DETECTION FOR THE ELDERLY AT HOME

> **Project:** Design of an IoT System for Remote Monitoring of ECG, Body Temperature and Fall Detection for the Elderly at Home  
> **Author:** [TsByinChei](https://github.com/tsbyinchei)  
> **Repository:** [IoMT-ECG-FallDetection](https://github.com/tsbyinchei/IoMT-ECG-FallDetection)  
> **Version:** 2.0 (Engineering Architecture Release)

---

## 📑 TABLE OF CONTENTS
1. [Architecture Overview & Application Context](#1-architecture-overview--application-context)
2. [Hardware Subsystem: Sensors, Actuators & Microcontrollers](#2-hardware-subsystem-sensors-actuators--microcontrollers)
3. [Data Flow Model & Biomedical Signal Processing Pipeline](#3-data-flow-model--biomedical-signal-processing-pipeline)
4. [Data Communication Models in the IoT System](#4-data-communication-models-in-the-iot-system)
5. [Communication Protocol Architecture & Let's Encrypt SSL/TLS Security Mechanism](#5-communication-protocol-architecture--lets-encrypt-ssltls-security-mechanism)
6. [IoT Functional Layered Architecture](#6-iot-functional-layered-architecture)
7. [4-Layer IoT Communication Model Mapped to OSI & TCP/IP](#7-4-layer-iot-communication-model-mapped-to-osi--tcpip)
8. [Optimization Mechanisms & System Fault Tolerance](#8-optimization-mechanisms--system-fault-tolerance)
9. [Appendix: Source Code & Reference Documentation](#9-appendix-source-code--reference-documentation)

---

## 1. ARCHITECTURE OVERVIEW & APPLICATION CONTEXT

### 1.1. Technical & Practical Context
For elderly individuals living at home, in nursing facilities, or alone, three critical and common health risks require continuous monitoring:
- **Cardiac Arrhythmias:** Atrial fibrillation episodes, paroxysmal tachycardia, or dangerous premature contractions often occur transiently during daily activities, requiring continuous real-time electrocardiogram (ECG) acquisition at a high sampling rate ($\ge 200\text{ Hz}$).
- **Body Temperature Abnormalities:** Elderly individuals have impaired thermoregulation, making them susceptible to high infection-related fevers or sudden nocturnal hypothermia, requiring continuous periodic monitoring so caregivers can intervene promptly.
- **Fall Incidents:** Elderly individuals who fall often lose consciousness or suffer injuries and fractures, leading to "Long Lie" syndrome where they cannot reach a phone to call for help. Detecting the impact and sending an immediate remote emergency alert is critical to preserving the "golden hour" for rescue.

### 1.2. Comprehensive IoT Architecture Solution
The system is designed around an **Edge-Cloud Hybrid Architecture**, providing end-to-end monitoring of three vital signs and critical events for elderly patients at home:
- **Wearable Sensor Node (ESP32-C3):** A compact chest-worn device that continuously measures cardiac biopotential (AD8232 @ 250Hz), 3-axis motion acceleration (MPU-6050 @ 125Hz), and skin surface temperature (DS18B20 1-Wire).
- **Edge Processing Gateway (ESP32):** Placed in the bedroom or living room, it receives local sensor data over Wi-Fi, runs a 50Hz IIR Notch digital filter and the Pan-Tompkins BPM algorithm, renders a 60 FPS OLED display, triggers a high-decibel alarm buzzer on fall detection, and forwards data to the Cloud.
- **Cloud Infrastructure & Remote Caregiver Monitoring:** Routes messages through a TLS 1.3-encrypted MQTT Broker, updates an interactive Web Dashboard, and dispatches instant emergency alerts via Telegram Bot & Zalo API to family members' phones.

```mermaid
flowchart LR
    A["Node C3 (Chest-Worn Sensor)"] -->|"UDP Datagram (4ms/sample)"| B["Gateway ESP32 (Edge Hub)"]
    B -->|"WSS / TLS 1.3 (Port 443)"| C["EMQX MQTT Broker (Cloud Server)"]
    C --> D["Web Monitoring Dashboard"]
    C --> E["Telegram / Zalo Alert Bot"]
    B -->|"UART 115200 Baud"| F["MATLAB Analytics Engine"]
```

---

## 2. HARDWARE SUBSYSTEM: SENSORS, ACTUATORS & MICROCONTROLLERS

The hardware architecture clearly separates **Sensors (Input)**, **Processing Units (MCUs)**, and **Actuators (Output)**:

| Subsystem Category | Component / Device | Interface Standard | Operating Frequency / Specs | Technical Role in the System |
| :--- | :--- | :--- | :--- | :--- |
| **Sensor** | **AD8232** (Analog Front-End) | Analog Voltage + GPIO | $250\text{ Hz}$ ($4\text{ ms}$ period) | Acquires $\mu\text{V}$-level cardiac biopotentials, amplifies them, outputs $0\text{--}3.3\text{V}$ analog signal and `LO+`/`LO-` leads-off flags. |
| **Sensor** | **MPU-6050** (6-DOF IMU) | I2C Fast-Mode ($400\text{ kHz}$) | $125\text{ Hz}$ ($8\text{ ms}$ period) | Measures 3-axis acceleration ($\pm 8g$) and 3-axis angular velocity ($\pm 2000^\circ/\text{s}$) for impact and posture detection. |
| **Sensor** | **DS18B20** (Temperature Sensor) | Dallas 1-Wire Bus | $1\text{ Hz}$ (12-bit conversion) | Measures body surface temperature across $-55^\circ\text{C} \text{ to } +125^\circ\text{C}$ with $0.0625^\circ\text{C}$ resolution and CRC-8 verification. |
| **Microcontroller** | **ESP32-C3 SuperMini** | On-chip RF, I2C, ADC, 1-Wire | 32-bit RISC-V CPU @ $160\text{ MHz} / 80\text{ MHz}$ | Acquires edge sensor data, manages sampling state machine, packs 60-byte binary UDP frames (extended 62-byte with CRC-16). |
| **Microcontroller** | **ESP32 Gateway Dev Module** | Dual-Core, I2C, UART, Wi-Fi | Xtensa LX6 CPU @ $240\text{ MHz}$ | Receives UDP streams, executes 50Hz IIR Notch filter, Pan-Tompkins algorithm, OLED rendering, and TLS 1.3 MQTT encryption. |
| **Actuator** | **Active Buzzer** | Digital Output (GPIO 23) | Acoustic frequency $\approx 2.3\text{ kHz}$ | Emits high-decibel audio alarm ($\ge 85\text{ dB}$) in emergency Latching Siren mode. |
| **Actuator** | **SH1106 OLED Display** | Hardware I2C ($400\text{ kHz}$) | $128 \times 64\text{ px}$ resolution | Renders 60 FPS scrolling ECG waveform, vital signs (HR, Temp, SMV), and network diagnostics. |
| **Actuator** | **Status Indicator LED** | Digital Output (GPIO 8 on C3) | Blink rate $2\text{--}10\text{ Hz}$ | Provides visual feedback for wireless link status and Network Roaming state. |

---

### 2.1. Detailed Microcontroller Specifications

#### A. Wearable Sensor Node MCU: [ESP32-C3 SuperMini](ESP32C3%20Example/ESP32C3%20Example.ino)
- **Processor Architecture:** Single-core 32-bit RISC-V RV32IMC, max clock $160\text{ MHz}$, integrated $400\text{ KB}$ SRAM and $384\text{ KB}$ ROM.
- **Form Factor & Weight:** Ultra-compact footprint ($22.5 \times 18\text{ mm}$), ideal for chest-worn biomedical devices (Wearable Holter/Patch).
- **Signal Acquisition Subsystem:**
  - Internal 12-bit ADC channel (GPIO 1 / ADC1_CH1) with polynomial-interpolated reference voltage calibration to eliminate non-linear error at the $0\text{V}$ and $3.3\text{V}$ rails.
  - Hardware I2C interface at $400\text{ kHz}$ connected to MPU-6050 (SDA: GPIO 6, SCL: GPIO 7); GPIO 2 and GPIO 3 are used for AD8232 leads-off detection signals (LO-, LO+).
  - Microsecond-timed software 1-Wire interface connected to the DS18B20 temperature sensor (GPIO 4).
- **System Responsibilities:**
  1. Maintain a precision microsecond timer (`micros()`) for fixed-rate ECG sampling at $250\text{ Hz}$ (jitter $< 5\mu\text{s}$).
  2. Run a Non-blocking State Machine for reading DS18B20 to completely eliminate the $750\text{ ms}$ CPU stall during temperature conversion.
  3. Buffer 25 ECG samples into a fixed **62-byte** binary frame (with CRC-16-CCITT) and transmit over a UDP Datagram Socket.

#### B. Edge Processing Gateway MCU: [ESP32 Gateway (Xtensa Dual-Core LX6)](ESP32%20Example/ESP32%20Example.ino)
- **Processor Architecture:** Independent Dual-Core (Core 0 and Core 1) 32-bit Tensilica Xtensa LX6, $240\text{ MHz}$ clock, $520\text{ KB}$ SRAM.
- **SMP Concurrency Model:**
  - **Core 0:** Handles the entire network protocol stack (TCP/IP, Wi-Fi Driver, mbedTLS SSL/TLS 1.3 encryption, SNTP Synchronization, and the MQTT Client daemon).
  - **Core 1:** Dedicated to real-time floating-point Digital Signal Processing (DSP): 50Hz IIR Notch filter, Pan-Tompkins QRS peak detection, SH1106 OLED rendering, and GPIO button interrupt monitoring.
- **System Responsibilities:**
  1. Simultaneously initialize dual wireless network interfaces (Dual Wi-Fi Mode: SoftAP + Station).
  2. Receive UDP packet streams from Node C3 on local port 4210.
  3. Compute instantaneous heart rate (BPM) and execute the two-stage fall verification algorithm.
  4. Maintain a secure WSS connection to Cloudflare Edge and trigger the emergency alert pipeline.

---

### 2.2. Biomedical Sensor Technical Specifications

#### A. AD8232 ECG Sensor (Biopotential Analog Front-End)
- **Operating Principle:** Cardiac muscle electrical activity generates tiny voltage gradients that propagate to the skin surface at micro-level amplitudes ($\approx 0.5\text{--}4\text{ mV}$). The AD8232 integrates an Instrumentation Amplifier, a 2-pole high-pass filter ($0.5\text{ Hz}$) to reject electrode-skin half-cell potential drift, and a 3-pole low-pass filter ($40\text{ Hz}$) to suppress electromyographic (EMG) muscle noise.
- **Lead Placement Configuration:**
  - Red Electrode (RA - Right Arm): Placed below the right clavicle.
  - Yellow Electrode (LA - Left Arm): Placed below the left clavicle.
  - Green Electrode (RL - Right Leg): Placed on the lower rib/hip or abdomen as the Right Leg Drive (RLD) common-mode reference electrode.
- **Leads-Off Detection Mechanism:**
  - The AD8232 integrates an ultra-low leakage current comparator ($100\text{ nA}$) via two digital logic pins: `LO+` (GPIO 6) and `LO-` (GPIO 7).
  - When any electrode pad detaches from the patient's skin, the comparator immediately pulls the corresponding logic pin HIGH. Node C3 immediately sets `leadsOff = 1`, the Gateway switches the OLED display to `"HO DIEN CUC!"`, and pauses the BPM algorithm to prevent false heart rate alarms.

#### B. MPU-6050 Inertial Measurement Unit (6-DOF IMU)
- **Measurement Characteristics:** Integrates a 3-axis MEMS accelerometer ($A_x, A_y, A_z$) and a 3-axis MEMS gyroscope ($G_x, G_y, G_z$).
- **Hardware Register Configuration:**
  - Acceleration range: $\pm 8g$ ($4096\text{ LSB}/g$ sensitivity) to capture high-frequency impact peaks without saturating the internal 16-bit ADC.
  - Angular velocity range: $\pm 2000^\circ/\text{s}$ ($16.4\text{ LSB}/(^\circ/\text{s})$ sensitivity).
  - Integrated Digital Low-Pass Filter (DLPF): $260\text{ Hz}$ bandwidth to preserve impact shock waveforms.
- **Posture & Kinematics Recognition Algorithm:**
  - **Signal Magnitude Vector (SMV):**
    $$\text{SMV} = \sqrt{A_x^2 + A_y^2 + A_z^2}$$
  - Static state (standing/sitting still): $\text{SMV} \approx 1.0g$ (gravitational acceleration).
  - Free-fall state: $\text{SMV} \le 0.6g$.
  - Floor impact shock: $\text{SMV} \ge 2.8g$.
  - **Body Tilt Angle ($\theta$):**
    $$\theta = \arccos\left(\frac{A_z}{\text{SMV}}\right) \times \frac{180}{\pi}$$
  - When $\theta \ge 40^\circ$ and resultant angular velocity $\omega = \sqrt{G_x^2 + G_y^2 + G_z^2} < 45^\circ/\text{s}$, the system confirms the subject is lying motionless on the floor.

#### C. DS18B20 Digital Temperature Sensor (1-Wire)
- **Technical Characteristics:** Digital semiconductor temperature sensor communicating over Dallas Semiconductor's proprietary 1-Wire bus.
- **Resolution & Conversion Time:** Configured at 12-bit ($0.0625^\circ\text{C}$ step size) with an internal conversion delay $t_{\text{conv}} \approx 750\text{ ms}$.
- **Asynchronous State Machine:**
  - Every $1\text{s}$, the state machine issues the `0x44` (Convert T) command and returns within $2\text{ ms}$.
  - The CPU continues executing the $4\text{ ms}$ ECG ADC sampling loop without blocking.
  - After $1000\text{ ms}$, the state machine transitions to reading the Scratchpad (`0xBE`), retrieves 9 bytes of data, and validates integrity using the **CRC-8** polynomial:
    $$P(x) = x^8 + x^5 + x^4 + 1$$
  - Only when the received CRC byte matches the computed CRC-8 over the 8 data bytes is the temperature value updated in the telemetry struct.

---

### 2.3. Actuators & Display Technical Specifications

#### A. Active Alarm Buzzer (GPIO 23)
- A 5V Active Buzzer module is driven directly via GPIO 23 of the ESP32 Gateway.
- Because the Active Buzzer contains an internal oscillator circuit, driving GPIO 23 HIGH ($3.3\text{V}$) automatically produces a fixed-frequency $\approx 2.5\text{ kHz}$ alarm tone at $\ge 85\text{ dB}$ (measured at $10\text{ cm}$), drawing $\approx 30\text{ mA}$ nominal current.
- Operates in **Latching Alarm State**: Once a fall event is confirmed, the buzzer remains continuously active until a caregiver presses the physical BOOT button on the Gateway or sends a `{"cmd":"mute"}` command from the Web Dashboard over MQTT topic `biomed/gateway/cmd`.

#### B. $1.3\text{-inch}$ SH1106 Graphic OLED Display (I2C)
- $128 \times 64$ pixel resolution, controlled over the I2C bus at address `0x3C`.
- Multi-page UI design (4 Functional Pages):
  - **Page 0 (ECG Waveform Focus):** Renders a real-time scrolling ECG waveform (128-pixel Rolling Buffer) at $60\text{ FPS}$, alongside BPM and SMV acceleration.
  - **Page 1 (Clinical Vitals):** Displays a clinical summary (BPM, Body Temperature $^\circ\text{C}$, and alert statuses: High Fever, Tachycardia, Bradycardia, Leads-Off).
  - **Page 2 (Motion & Fall Diagnostics):** Displays a live acceleration bar gauge ($0\text{--}4.0g$), a $2.2g$ fall threshold marker, and a cumulative fall event counter.
  - **Page 3 (System & Network Diagnostics):** Displays Wi-Fi Router connection status, local IP address, MQTT WSS Cloud session status, and total received UDP packet count.

---

## 3. DATA FLOW MODEL & BIOMEDICAL SIGNAL PROCESSING PIPELINE

The end-to-end telemetry pipeline—from skin-surface biopotential acquisition to caregiver dashboard visualization—follows a strict 5-step sequence:

```mermaid
sequenceDiagram
    autonumber
    participant Patient as Patient Subject
    participant C3 as Node ESP32-C3 (Chest-Worn)
    participant GW as Gateway ESP32 (Edge Hub)
    participant Cloud as Cloudflare Edge & EMQX Broker
    participant Client as Web Dashboard & Alert Bots

    Patient->>C3: AD8232 Cardiac Biopotential & MPU-6050 Acceleration
    Note over C3: Sample ECG @ 250Hz (4ms) & IMU @ 125Hz (8ms)<br/>Pack 60-byte binary struct_message
    C3->>GW: Send UDP Datagram on Port 4210 (Latency < 3ms)
    Note over GW: 50Hz IIR Notch Filter for mains hum removal<br/>Pan-Tompkins QRS Detection -> Compute BPM<br/>2-Stage Fall Verification (Impact & Post-fall)
    alt Fall Event or Critical Arrhythmia Confirmed
        GW-->>GW: Latch Active Buzzer on GPIO 23 continuously
        GW->>Client: Trigger Emergency Webhooks (Telegram / Zalo)
    end
    GW->>Cloud: Publish JSON Payload via MQTT over WSS (Port 443 / TLS 1.3)
    Cloud->>Client: Broadcast Telemetry to Web Dashboard (Canvas 60 FPS)
```

### Detailed 5-Step Processing Pipeline:

1. **Step 1: Edge Signal Acquisition & Serialization:**
   - The ESP32-C3 ADC quantizes the AD8232 analog output at 12-bit resolution ($0\text{--}4095$ levels) at $f_s = 250\text{ Hz}$.
   - Every $100\text{ ms}$, the buffer accumulates 25 consecutive ECG samples and packs them with the remaining vital fields into a tightly packed binary struct:
     ```cpp
     // 1. Baseline Binary Struct (60 Bytes):
     typedef struct __attribute__((packed)) struct_message {
       uint16_t ecgSamples[25]; // 50 bytes (25 samples x 2 bytes @ 250Hz = 100ms)
       float    bodyTemp;       // 4 bytes  (IEEE 754 surface body temperature)
       float    smv;            // 4 bytes  (Peak Signal Magnitude Vector)
       uint8_t  leadsOff;       // 1 byte   (Smart Leads-off flag)
       uint8_t  fallDetected;   // 1 byte   (Two-stage fall confirmation flag)
     } struct_message;          // Total: exactly 60 bytes (50 + 4 + 4 + 1 + 1)

     // 2. Extended Medical Integrity Struct with CRC-16 (62 Bytes):
     // Compliant with IEC 62304 / ISO 13485 medical device software standards:
     typedef struct __attribute__((packed)) struct_message_extended {
       uint16_t ecgSamples[25]; // 50 bytes
       float    bodyTemp;       // 4 bytes
       float    smv;            // 4 bytes
       uint8_t  leadsOff;       // 1 byte
       uint8_t  fallDetected;   // 1 byte
       uint16_t crc16;          // 2 bytes  (CRC-16-CCITT checksum, poly 0x1021)
     } struct_message_extended; // Total: exactly 62 bytes
     ```
2. **Step 2: Low-Latency Local Wireless Transport:**
   - The 60-byte (or extended 62-byte) binary frame is transmitted directly via a **UDP Datagram Socket** on port 4210 to the Gateway's IP address.
   - By avoiding TCP's 3-way handshake and ACK/NACK retransmission overhead, this achieves ultra-low transport latency ($\tau < 3\text{ ms}$) and minimizes battery consumption on the wearable node.
3. **Step 3: Edge Digital Signal Processing & Event Verification (Edge DSP & Analytics):**
   - **50Hz IIR Notch Filter (Band-stop Filter):** Processes raw ECG samples to eliminate $50\text{ Hz}$ mains powerline electromagnetic interference not fully attenuated by passive hardware filters:
     $$y[n] = b_0 x[n] + b_1 x[n-1] + b_2 x[n-2] - a_1 y[n-1] - a_2 y[n-2]$$
   - **Pan-Tompkins Algorithm:** Applies a first-order derivative to emphasize R-wave slopes, squares the signal to eliminate negative values and amplify high-frequency peaks, and applies Moving Window Integration to detect QRS complexes and measure the R-R interval ($t_{RR}$), yielding heart rate:
     $$\text{BPM} = \frac{60000}{t_{RR} \text{ (ms)}}$$
   - **Two-Stage Fall Verification:** Combines impact shock detection with a $2.5\text{-second}$ post-fall immobility check to eliminate false alarms from vigorous daily movements.
4. **Step 4: Transport Encryption & Secure Cloud Ingestion:**
   - The Gateway serializes telemetry into JSON and publishes it over **MQTT over WebSocket Secure (WSS)** on port 443 through a Cloudflare Zero Trust Tunnel.
   - All traffic is encrypted with **TLS 1.3** and authenticated against the **Let's Encrypt (ISRG Root X1)** root certificate chain.
5. **Step 5: Clinical Visualization & Multi-Channel Emergency Response:**
   - **Web PWA Monitoring Interface:** Caregivers receive real-time streams over binary WSS and inspect the ECG waveform rendered on an HTML5 Canvas at $60\text{ FPS}$.
   - **Emergency Webhooks:** When a fall or critical arrhythmia is verified, the Gateway immediately invokes HTTPS REST APIs to dispatch emergency alerts to **Telegram Bot** and **Zalo Official Account API**.

---

## 4. DATA COMMUNICATION MODELS IN THE IoT SYSTEM

The communication architecture simultaneously integrates **5 standard IoT communication models**:

```mermaid
flowchart TD
    subgraph M1 ["1. Push Model"]
        P1["Node C3"] -->|"Periodic Push 100ms (UDP)"| P2["Gateway ESP32"]
        P2 -->|"Periodic Push 200ms (MQTT Pub)"| P3["EMQX Cloud Broker"]
        P3 -->|"Live Stream Push (WSS)"| P4["Web Dashboard"]
    end

    subgraph M2 ["2. Publish / Subscribe Model"]
        S1["Gateway (Publisher)"] -->|"Publish: biomed/patient/data"| S2["MQTT Broker\n(Message Dispatcher)"]
        S2 -->|"Deliver"| S3["Web Client (Subscriber)"]
        S2 -->|"Deliver"| S4["MATLAB Processor (Subscriber)"]
        S2 -->|"Deliver"| S5["Python Analytics (Subscriber)"]
    end

    subgraph M3 ["3. Request / Response Model"]
        R1["Client Browser"] -->|"HTTPS GET index.html, app.js"| R2["Web Host Server"]
        R2 -->|"200 OK (UI Assets)"| R1
        R3["Gateway ESP32"] -->|"HTTPS POST sendMessage"| R4["Telegram / Zalo Cloud API"]
    end
```

### Comparative Analysis of the 5 Applied Communication Models:

| Communication Model | Execution Scope in System | Technical Mechanism | Design Advantages & Role |
| :--- | :--- | :--- | :--- |
| **1. Push Model** | - Node C3 $\rightarrow$ Gateway (UDP)<br>- Gateway $\rightarrow$ Cloud (MQTT Pub)<br>- Cloud $\rightarrow$ Web (WebSocket) | The sender proactively pushes data frames as soon as the sampling buffer is full, without waiting for a receiver poll. | Eliminates polling latency, achieving high-frequency real-time updates ($< 10\text{ ms}$). |
| **2. Publish / Subscribe (Pub/Sub)** | - Gateway $\leftrightarrow$ EMQX Broker $\leftrightarrow$ Web PWA / MATLAB / Python | Publishers and Subscribers are decoupled in logic and linked solely through message topics (`biomed/patient/data`, `biomed/patient/alert`). | High scalability: Multiple family members and caregivers can monitor concurrently without increasing load on the Gateway. |
| **3. Request / Response** | - Browser loading the Web App<br>- Gateway calling Telegram / Zalo APIs | The client initiates a Request; the server processes the logic and returns a status code and payload (Response 200 OK). | Ensures standard compatibility with global Webhook platforms and messaging APIs. |
| **4. Client - Server** | - Browser $\leftrightarrow$ Static Web Server<br>- ESP32 $\leftrightarrow$ NTP Time Servers | Clients actively connect to a central server identified by a fixed FQDN to request resources or time synchronization. | Centralized resource management, identity verification, and system configuration synchronization. |
| **5. Peer-to-Peer / Point-to-Point** | - Node C3 $\leftrightarrow$ Gateway (Internal SoftAP channel) | Node C3 connects directly to the Gateway's Wi-Fi SoftAP (`192.168.4.1`) without an intermediate router or Internet access. | Guarantees fully autonomous local alarming even if the home Internet connection fails. |

---

## 5. COMMUNICATION PROTOCOL ARCHITECTURE & LET'S ENCRYPT SSL/TLS SECURITY MECHANISM

### 5.1. Protocol Stack Matrix

| Protocol Layer | Application / Transport Protocol | Network Port / Bus | Data Format | Deployment Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Peripheral Interface** | I2C, 1-Wire, UART | On-board hardware buses | Binary / Digital registers | Interfaces with MPU-6050, OLED, DS18B20, and MATLAB Serial port. |
| **Transport Layer** | **UDP (Datagram Socket)** | Port 4210 | 62-byte binary struct (+CRC16) | High-speed raw vital sign streaming between Node C3 and Gateway. |
| **Transport Layer** | **TCP (Stream Socket)** | Port 443 | Byte stream | Ensures reliable delivery for the WSS connection from Gateway to Cloud Broker. |
| **Security Layer** | **TLS 1.3 / mbedTLS** | Port 443 | Asymmetric & symmetric encryption | Protects medical telemetry and authenticates server identity via Let's Encrypt certificates. |
| **Application Layer** | **MQTT v3.1.1 over WSS** | URI: `/mqtt` | Standardized JSON string | Publishes medical vitals (ECG, HR, Temp, SMV) and delivers remote Gateway commands. |
| **Application Layer** | **HTTPS RESTful API** | Port 443 | JSON Payload | Triggers emergency alert webhooks to Telegram Bot API and Zalo Bot API. |
| **Application Layer** | **SNTP (Simple NTP)** | UDP Port 123 | 48-byte NTP time packet | Synchronizes atomic real-time clock for X.509 certificate validity checks. |

---

### 5.2. Deep Dive: Let's Encrypt Root Certificates (ISRG Root X1 / X2) & TLS 1.3 Verification

In Internet of Medical Things (IoMT) ecosystems, heart rate telemetry and patient event logs constitute sensitive medical data (subject to HIPAA / GDPR security standards). This project implements strong transport security by embedding the **Let's Encrypt Root CA** chain directly into the Gateway's flash memory and executing a **TLS 1.3** handshake via the **mbedTLS** cryptographic library.

```
+------------------------------------------------------------------------+
|                DIGITAL CHAIN OF TRUST (X.509 PKI)                      |
+------------------------------------------------------------------------+
|                                                                        |
|   [ISRG Root X1 (RSA 4096)]       or     [ISRG Root X2 (ECDSA P-384)]  |
|   (Root CA - Embedded directly in Gateway firmware via ISRG_ROOT_CA)   |
|                                |                                       |
|                                v                                       |
|                [Let's Encrypt R3 / R10 / R11 / E1]                     |
|                (Intermediate CA - Issuing Authority)                   |
|                                |                                       |
|                                v                                       |
|                     [mqtt.tsbyin.io.vn]                                |
|   (End-Entity / Leaf Certificate - Server Domain Certificate)          |
|   - Issued with SAN: mqtt.tsbyin.io.vn                                 |
|   - Encryption: TLS 1.3 (Cipher: TLS_AES_256_GCM_SHA384)               |
|                                                                        |
+------------------------------------------------------------------------+
```

#### A. ISRG Root X1 & X2 Certificate Pair in Firmware
The Gateway firmware ([ESP32 Example.ino](ESP32%20Example/ESP32%20Example.ino#L85-L146)) stores the PEM-encoded root certificate pair directly in Flash ROM:
1. **ISRG Root X1:**
   - **Issuer:** Internet Security Research Group (ISRG).
   - **Public Key Algorithm:** RSA 4096-bit with SHA-256 signature hashing.
   - **Purpose:** Guarantees universal compatibility across cryptographic libraries and server platforms.
2. **ISRG Root X2:**
   - **Public Key Algorithm:** Elliptic Curve ECDSA (NIST P-384).
   - **Purpose:** Minimizes signature footprint and reduces hardware verification overhead on embedded microcontrollers.

#### B. Certificate Chain Verification on ESP-IDF mbedTLS
When the Gateway initiates a WSS connection to `wss://mqtt.tsbyin.io.vn/mqtt`:
1. `initAndStartMQTT()` configures the `esp_mqtt_client_config_t` struct:
   ```cpp
   mqtt_cfg.broker.address.uri = "wss://mqtt.tsbyin.io.vn/mqtt";
   mqtt_cfg.broker.verification.certificate = ISRG_ROOT_CA;
   mqtt_cfg.broker.verification.common_name = "mqtt.tsbyin.io.vn";
   mqtt_cfg.broker.verification.skip_cert_common_name_check = false;
   ```
2. Cloudflare Edge presents the certificate chain containing the `mqtt.tsbyin.io.vn` leaf certificate and the `R3/R10` intermediate certificate.
3. **mbedTLS** running on ESP32 Core 0 performs reverse chain verification:
   - Uses the `ISRG Root X1` Public Key in Flash to verify the signature of Intermediate CA `R3`.
   - Uses the Intermediate CA `R3` Public Key to verify the signature of End-Entity Certificate `mqtt.tsbyin.io.vn`.
   - Matches the server hostname against the certificate's Common Name (CN) and Subject Alternative Name (SAN) to confirm an exact match with `mqtt.tsbyin.io.vn`.
   - Prevents DNS Spoofing and Man-in-the-Middle (MitM) attacks.

---

### 5.3. Critical Role of Real-Time Clock Synchronization (SNTP) for X.509 Certificate Validity

One of the most common reasons embedded IoT devices fail SSL/TLS handshakes is **System Time Skew**:

#### A. Root Cause of X.509 Certificate Verification Failure
Every X.509 digital certificate mandates two validity window fields:
- **`notBefore`:** Start of certificate validity (e.g., `2026-08-21 00:00:00 UTC`).
- **`notAfter`:** Expiration of certificate validity (e.g., `2026-11-19 23:59:59 UTC`).

The ESP32 microcontroller **lacks a battery-backed hardware RTC**. Consequently, after every power cycle or hardware reset, the FreeRTOS system clock resets to **Unix Epoch 0 (00:00:00 UTC on 1970-01-01)**.

If the Gateway attempts a TLS 1.3 handshake while the system clock is still at 1970:
- `mbedtls_x509_crt_verify()` compares the system clock ($1970$) against the server certificate's `notBefore` ($2026$).
- Because the client's current time precedes the certificate issuance date, mbedTLS immediately rejects the certificate with a fatal error flag:
  $$\text{MBEDTLS\_X509\_BADCERT\_FUTURE} \quad \text{or} \quad \text{MBEDTLS\_X509\_BADCERT\_EXPIRED}$$
- Returned error code: `MBEDTLS_ERR_X509_CERT_VERIFY_FAILED (-0x2700)`. The handshake aborts immediately, dropping the Cloud Broker connection.

#### B. Three-Layer Mitigation in Gateway Firmware ([ESP32 Example.ino](ESP32%20Example/ESP32%20Example.ino#L953-L968))
The system resolves this issue with a 3-layer defense mechanism:
1. **Fallback Epoch Pre-seeding:**
   Immediately upon Wi-Fi connection—before NTP responds—the Gateway pre-seeds a minimum valid timestamp inside the certificate's validity window:
   ```cpp
   // Seed baseline system time (October 2026 ~ Epoch 1791558000)
   struct timeval tv = { .tv_sec = 1791558000 };
   settimeofday(&tv, NULL);
   ```
2. **SNTP Time Synchronization:**
   Queries two global atomic NTP server pools simultaneously over UDP port 123:
   ```cpp
   configTime(7 * 3600, 0, "pool.ntp.org", "time.google.com");
   ```
3. **Time Sync Barrier:**
   The Gateway runs a bounded timeout loop to confirm `now` has crossed the safe epoch threshold before allowing `initAndStartMQTT()` to invoke `esp_mqtt_client_start()`:
   ```cpp
   time_t now = time(nullptr);
   int ntpWait = 0;
   while (now < 1791500000 && ntpWait < 10) {
     delay(200);
     now = time(nullptr);
     ntpWait++;
   }
   ```

---

### 5.4. Cloudflare Zero Trust Tunnel & Edge Termination Architecture

The system adopts a modern **No Port Forwarding / Zero Trust Architecture**:

```
+------------------+               +---------------------------+               +------------------+
|  ESP32 Gateway   |  WSS (TLS1.3) |   Cloudflare Global Edge  |  Multiplexed  |  Ubuntu Server   |
|   (Home Node)    |-------------->|   (Edge Termination 443)  |==============>|  (EMQX Broker)   |
+------------------+               +---------------------------+    Tunnel     +------------------+
         ▲                                       ▲                  (QUIC)              ▲
         │                                       │                                      │
   Client mbedTLS                         Let's Encrypt /                         cloudflared
   X.509 Handshake                        Edge Certificate                          daemon
```

1. **Operating Concept:** Instead of requiring users to configure NAT Port Forwarding on a home router (which exposes ports to scanning and malware), the internal Ubuntu Server runs the `cloudflared` daemon.
2. **Outbound-Only Tunnel:** `cloudflared` proactively establishes an outbound multiplexed tunnel (over QUIC/HTTP2) from inside the local network to Cloudflare's global edge nodes.
3. **Edge SSL Termination:**
   - When the Gateway connects to `mqtt.tsbyin.io.vn:443`, TLS is terminated at the nearest Cloudflare edge node using a valid Let's Encrypt / Google Trust Services edge certificate.
   - Traffic is then encrypted and forwarded over the `cloudflared` tunnel to the internal EMQX Broker service ports (`8083` for WebSocket or `1883` for MQTT TCP).
4. **Medical Security Benefits:**
   - Completely masks the origin IP address of the medical telemetry server.
   - Eliminates Distributed Denial-of-Service (DDoS) exposure, LAN intrusion vectors, and packet-injection attacks.

---

## 6. IoT FUNCTIONAL LAYERED ARCHITECTURE

Following industrial IoT design standards, the system architecture is decomposed into **4 specialized functional layers**:

```mermaid
flowchart TD
    subgraph L4 ["LAYER 4: APPLICATION & BUSINESS LOGIC"]
        A1["Web Dashboard PWA (HTML5 Canvas 60 FPS)"]
        A2["Emergency Alerting: Telegram Bot & Zalo API"]
        A3["Advanced Signal Analytics: MATLAB Suite"]
    end

    subgraph L3 ["LAYER 3: MIDDLEWARE & EDGE COMPUTING"]
        M1["Edge Computing Gateway: 50Hz IIR Notch Filter, Pan-Tompkins QRS"]
        M2["Two-Stage Fall Verification Algorithm (Impact & Post-Fall)"]
        M3["Message Broker Infrastructure: EMQX MQTT Broker (Ubuntu Server)"]
        M4["Local Actuators: Active Buzzer (GPIO 23) & SH1106 I2C OLED"]
    end

    subgraph L2 ["LAYER 2: NETWORK & TRANSPORT"]
        N1["Local Wireless LAN: Wi-Fi SoftAP (BIOMED_GW 192.168.4.1)"]
        N2["Home Wireless Network: Wi-Fi Router (Multi-WiFi Roaming)"]
        N3["Local Transport Protocol: UDP Datagram Socket (Port 4210)"]
        N4["Secure Cloud Protocol: MQTT over WSS (TLS 1.3 / Port 443)"]
    end

    subgraph L1 ["LAYER 1: PERCEPTION & SENSING"]
        S1["ECG Sensor AD8232 (Biopotential Analog Front-End)"]
        S2["Inertial Sensor MPU-6050 (6-DOF Accel / Gyroscope)"]
        S3["Digital Body Temperature Sensor DS18B20 (1-Wire Bus)"]
        S4["Edge Acquisition MCU ESP32-C3 SuperMini (RISC-V 80MHz)"]
    end

    L1 -->|"Raw Telemetry (UDP 62 bytes / 100ms with CRC-16)"| L2
    L2 -->|"Digitized Packet Forwarding"| L3
    L3 -->|"Filtered Vital Signs & Alerts"| L4
```

### Detailed 4-Layer Functional Specification:

| Functional Layer | Hardware & Software Components | Core Technical Responsibilities |
| :--- | :--- | :--- |
| **Layer 1: Perception & Sensing** | - AD8232, MPU-6050, DS18B20 sensors<br>- Wearable ESP32-C3 SuperMini MCU | - Directly measures physical quantities and skin-surface biopotentials.<br>- Performs 12-bit Analog-to-Digital Conversion (ADC) and synchronous binary framing. |
| **Layer 2: Network & Transport** | - IEEE 802.11 b/g/n Wi-Fi (2.4 GHz)<br>- UDP Socket & WSS TCP protocols | - Provides short-range wireless PAN and wide-area WAN transport.<br>- Routes vital sign packets with low latency and high reliability. |
| **Layer 3: Middleware & Edge Computing** | - Dual-Core ESP32 Gateway (Core 1 DSP)<br>- EMQX MQTT Broker on Ubuntu | - Executes Edge Computing: 50Hz IIR Notch filtering and Pan-Tompkins QRS detection.<br>- Performs kinematic fall verification, session management, and local buzzer activation. |
| **Layer 4: Application & Business Logic** | - Web PWA v1.9 (`https://iomt.tsbyin.dev`) featuring Clinical Telemetry HUD Strip, 60 FPS Phosphor Sweep Oscilloscope, Stacking-Context-isolated Mobile Drawer System, and InfluxDB 60s Replay Engine<br>- Telegram & Zalo Emergency Bots<br>- MATLAB analytics suite | - Renders clinical ECG waveforms and continuous vital sign telemetry (HR Pulse LED, Body Temp, Impact SMV).<br>- Dispatches instant multi-channel emergency notifications to family and caregivers.<br>- Provides a 60-second pre/post-fall waveform replay interface at native $250\text{ Hz}$ resolution. |

---

## 7. 4-LAYER IoT COMMUNICATION MODEL MAPPED TO OSI & TCP/IP

To contextualize the system within standard computer networking theory, the table below maps the project's 4-layer IoT communication stack against the **7-Layer OSI Reference Model** and the **4-Layer TCP/IP Model**:

```
+-------------------------------+-------------------------------+-----------------------------------------------+
|       OSI MODEL (7 LAYERS)    |     TCP/IP MODEL (4 LAYERS)   |         PROJECT IoT COMMUNICATION MODEL       |
+-------------------------------+-------------------------------+-----------------------------------------------+
| 7. Application Layer          |                               |                                               |
| 6. Presentation Layer         | 4. Application Layer          | 4. APPLICATION & BUSINESS LAYER               |
| 5. Session Layer              |                               |    - MQTT JSON, HTTPS REST, Web PWA, Chatbots |
+-------------------------------+-------------------------------+-----------------------------------------------+
|                               |                               | 3. SERVICE & PLATFORM LAYER (Middleware)      |
| 4. Transport Layer            | 3. Transport Layer            |    - EMQX Broker, TLS 1.3, Cloudflare Tunnel  |
|                               |                               |    - UDP (C3 -> GW) & TCP/WSS (GW -> Cloud)   |
+-------------------------------+-------------------------------+-----------------------------------------------+
| 3. Network Layer              | 2. Internet Layer             | 2. NETWORK & CONNECTIVITY LAYER               |
|                               |                               |    - IPv4 Addressing, Multi-WiFi Roaming      |
+-------------------------------+-------------------------------+-----------------------------------------------+
| 2. Data Link Layer (DLL)      | 1. Network Access Layer       | 1. PHYSICAL & SENSOR LAYER                    |
| 1. Physical Layer             |                               |    - RF 2.4GHz, I2C Fast-mode, 1-Wire, ADC    |
+-------------------------------+-------------------------------+-----------------------------------------------+
```

### Detailed Technology Allocation:

| IoT Communication Layer | Corresponding Reference Layers | Technology Standards / Protocols | Specific Technical Function in Project |
| :--- | :--- | :--- | :--- |
| **Layer 1: Physical & Sensor** | OSI L1, L2 / TCP-IP L1 | I2C ($400\text{ kHz}$), 1-Wire, 12-bit ADC, RF 2.4GHz | Acquires cardiac biopotential variations and mechanical acceleration, converting them into binary bitstreams. |
| **Layer 2: Network & Connectivity** | OSI L3 / TCP-IP L2 | Wi-Fi 802.11 b/g/n, IPv4, Subnet, DHCP | Establishes local wireless transport via SoftAP and routes through the home Wi-Fi Router. |
| **Layer 3: Service & Middleware** | OSI L4, L5, L6 / TCP-IP L3 | UDP Socket, TCP/WSS, TLS 1.3, EMQX Broker | Ensures data integrity, end-to-end encryption, and real-time message brokering. |
| **Layer 4: Application Layer** | OSI L7 / TCP-IP L4 | MQTT v3.1.1, HTTPS Webhook, HTML5/JS | Displays clinical ECG waveforms, vital sign metrics, local buzzer alarms, and multi-channel alerts. |

---

## 8. OPTIMIZATION MECHANISMS & SYSTEM FAULT TOLERANCE

### 8.1. Edge Computing – Independence from Internet Infrastructure
- **Limitation of Traditional IoT Architectures:** Streaming raw $250\text{ Hz}$ ECG waveforms to a cloud server for processing creates a hard dependency on Internet availability. Any fiber cut or network congestion completely disables arrhythmia and fall detection.
- **Project Solution:** The **50Hz IIR Notch Filter**, **Pan-Tompkins QRS detection**, **BPM calculation**, and **Two-Stage Fall Verification** all execute locally on the ESP32 Gateway. Even during a complete Internet outage, the Active Buzzer triggers immediately in the patient's room and the OLED continues rendering the live ECG waveform.

### 8.2. Two-Stage Fall Verification Algorithm
- **The False Alarm Problem:** Normal daily activities (vigorous arm swings, sitting down heavily on a bed, bending to pick up objects) can generate transient acceleration spikes $\ge 2.5g$, causing frequent false alarms if judged by a single acceleration threshold.
- **Two-Stage Kinematic Analysis:**
  1. **Stage 1 (Mechanical Impact Phase):**
     When total acceleration $\text{SMV} \ge 2.8g$, the system latches an impact-suspicion flag **without immediately triggering the alarm**.
  2. **Stage 2 (Post-Fall Inactivity & Posture Phase):**
     The system opens a **$2.5\text{-second}$** observation window:
     - If the patient continues moving (gyroscope angular velocity $\omega \ge 45^\circ/\text{s}$) or returns to an upright posture ($\theta < 40^\circ$), the suspicion flag is cleared as a normal daily activity.
     - Only when the patient remains **horizontal to the floor ($\theta \ge 40^\circ$) AND motionless ($\omega < 45^\circ/\text{s}$)** does the system confirm a true fall (`fallDetected = 1`), immediately latching the buzzer and dispatching emergency alerts.

### 8.3. Smart Multi-WiFi Roaming & Link Failover
- Node C3 runs a multi-network scanning and management state machine:
  1. **Priority 1:** Maintain a direct connection to the Gateway's `BIOMED_GW` SoftAP for minimum packet latency ($< 3\text{ ms}$).
  2. **Priority 2:** If the patient moves away from the bedroom and SoftAP signal strength drops severely ($\text{RSSI} < -85\text{ dBm}$) or consecutive packets are lost, Node C3 automatically roams to the **Home Wi-Fi Router**.
  3. While operating on the Home Router, Node C3 broadcasts UDP packets to the subnet broadcast address (`255.255.255.255`); the Gateway (connected to the same router) receives the stream seamlessly without interrupting vital-sign monitoring.

### 8.4. Hardware Dual-Core Asymmetric Multiprocessing
- Fully exploits the independent dual-core architecture of the ESP32 Xtensa LX6:
  - Isolates heavy networking tasks (Network I/O, mbedTLS, SNTP, MQTT) onto **Core 0**.
  - Runs real-time biomedical DSP tasks (Pan-Tompkins DSP, IIR Filtering, OLED Drawing) on **Core 1**.
  - Completely eliminates display stuttering or sampling jitter when the network stack performs complex TLS reconnection handshakes.

### 8.5. End-to-End Application-Layer Integrity (CRC-16)
- **Lower-Layer Checksums:** IEEE 802.11 MAC provides a hardware 32-bit FCS CRC, and LwIP IPv4 provides a 16-bit UDP Checksum to drop RF-corrupted frames.
- **IEC 62304 / ISO 13485 Medical Compliance:** Adds a **CRC-16-CCITT** checksum (Polynomial `0x1021`, initial value `0xFFFF`) at the Application Layer:
  - Reliably detects in-memory corruption (RAM bit-flips, pointer drift, DMA buffer fragmentation).
  - Prevents processing truncated binary packets (Socket Truncation) caused by LwIP buffer exhaustion.
  - Minimal compute cost: Bitwise CRC calculation over 60 bytes takes only $\approx 1.8\text{ }\mu\text{s}$ on the ESP32-C3 CPU ($< 0.05\%$ CPU load).

### 8.6. Tiered TSDB Storage & Pre/Post-Event Ring Buffer Snapshot
- **The Storage Explosion Problem:** At $250\text{ Hz}$, a single patient generates $21,600,000\text{ ECG samples/day}$. Continuously storing all raw samples in the Cloud would saturate bandwidth and exhaust server disk capacity within weeks.
- **Tiered Time-Series Storage Solution:**
  1. **Tier 1 - Periodic Downsampled Metrics Stream:**
     - Average heart rate (BPM), skin surface temperature ($^\circ\text{C}$), resultant acceleration (SMV), and leads-off flags are pushed to **InfluxDB v2** every **$5\text{ seconds}$**.
     - Extremely compact footprint: $\approx 17,280\text{ data points/day}$ ($\approx 1.5\text{ MB}$/day/patient), enabling multi-month or multi-year historical queries on Grafana Dashboards.
  2. **Tier 2 - Event-Triggered Circular Ring Buffer Snapshot:**
     - The ESP32 Gateway maintains an internal **Circular Ring Buffer** of $\mathbf{15\text{ KB SRAM}}$, continuously overwriting the most recent $7,500\text{ ECG samples}$ ($30\text{ seconds}$ pre-event).
     - When a clinical event is triggered:
       - Confirmed fall alert (`fallDetected == 1`).
       - Critical arrhythmia: Paroxysmal bradycardia ($\text{BPM} < 50$) or resting tachycardia ($\text{BPM} > 105$).
     - The Gateway immediately:
       1. Freezes the past $7,500\text{ samples}$ ($30\text{s}$ pre-event).
       2. Continues capturing the next $7,500\text{ samples}$ ($30\text{s}$ post-event).
       3. Packages the complete $60\text{-second}$ waveform ($15,000\text{ samples} \approx 300\text{ KB}$ compressed) and pushes it to InfluxDB or exports a `.mat` file, giving clinicians visual ECG evidence to distinguish cardiac syncope from mechanical slips. This data feeds directly into the **InfluxDB Replay Mode on the Web Dashboard** ([https://iomt.tsbyin.dev](https://iomt.tsbyin.dev)), allowing 60-second waveform playback at native $250\text{ Hz}$ with speed/scrub controls.

### 8.7. Wearable Node Power Management Strategy (Dynamic Frequency Scaling & Packet Batching)
- **Biomedical Constraint:** The MCU cannot enter Deep-sleep and wake on MPU-6050 motion interrupts, because life-threatening cardiac events frequently occur while elderly patients are asleep or resting.
- **Hardware & Firmware Optimization Strategy:**
  1. **Dynamic Frequency Scaling:** Reduces the ESP32-C3 CPU clock from $160\text{ MHz}$ down to **$80\text{ MHz}$** via `setCpuFrequencyMhz(80)` (still providing ample headroom for the $4.0\text{ ms}$ loop while cutting static CPU current by $35\%$).
  2. **Disable Unused Radios:** Completely disables the internal Bluetooth controller (`btStop()`, `esp_bt_controller_disable()`).
  3. **Wi-Fi Modem-sleep:** Allows the RF frontend to sleep between transmission intervals.
  4. **Packet Batching:** Batches $200\text{ ms}$ (50 ECG samples) per UDP packet to halve the Power Amplifier (PA) duty cycle.
  - **Empirical Results & Battery Projection:** On a 5V USB breadboard prototype (powered by a mini power bank), measured average current draw is only **$34.2\text{ mA}$**. With clock scaling and firmware optimizations applied, a custom PCB with a $500\text{--}1000\text{ mAh}$ Li-Po battery is projected to run continuously for **$13.0\text{--}14.5\text{ hours}$** (covering a full daytime cycle with overnight charging).
  - **Next-Generation Roadmap:** Transition the physical layer to **Bluetooth Low Energy (BLE 5.0 Coded PHY)** at $< 8\text{ mA}$ average draw to achieve $> 3\text{--}5\text{ days}$ of battery life.

---

## 9. APPENDIX: SOURCE CODE & REFERENCE DOCUMENTATION

All source code components and related technical documentation in the repository:

| Resource Category | Reference File Path | Technical Description |
| :--- | :--- | :--- |
| **Sensor Node Firmware** | [ESP32C3 Example.ino](ESP32C3%20Example/ESP32C3%20Example.ino) | Firmware for ECG, MPU-6050, DS18B20 acquisition and UDP transmission on ESP32-C3 SuperMini. |
| **Gateway Firmware** | [ESP32 Example.ino](ESP32%20Example/ESP32%20Example.ino) | Gateway firmware for Pan-Tompkins DSP, OLED display, Buzzer alarm, and MQTT WSS TLS 1.3. |
| **Sample Secrets Config** | [secrets_example.h](ESP32%20Example/secrets_example.h) | Template header for Wi-Fi Router credentials, MQTT credentials, and Telegram / Zalo API tokens. |
| **Web Monitoring UI** | [index.html](web/index.html) & [app.js](web/app.js) | Web PWA displaying 60 FPS ECG Canvas, vital signs, and remote buzzer mute controls. |
| **MATLAB Processing Script** | [matlab_serial_ecg_processor.m](MATLAB/matlab_serial_ecg_processor.m) | ECG signal analysis and algorithm verification tool over USB Serial. |
| **System Testing Guide** | [REPORT_GUIDE.md](REPORT_GUIDE.md) | Environment setup, empirical testing procedures, and detailed reporting guide. |
| **Security Specification** | [SECURITY.md](SECURITY.md) | Information security policy, credential management, and source code hardening. |
| **Project Overview** | [README.md](README.md) | Project introduction, detailed wiring diagrams, and quick-start deployment guide. |
