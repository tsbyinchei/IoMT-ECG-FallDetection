# 🤝 Contributing Guide
## Dual-MCU IoMT Wearable ECG Monitoring & Fall Detection System
**Maintainer:** TsByinChei ([@tsbyinchei](https://github.com/tsbyinchei)) • [contact@tsbyin.dev](mailto:contact@tsbyin.dev)

Thank you for your interest in contributing to this IoMT wearable medical monitoring project! Below are the technical guidelines and coding standards to ensure firmware reliability and biomedical signal accuracy.

---

## 🛠️ 1. DEVELOPMENT ENVIRONMENT SETUP

### 1.1. Hardware & Microcontrollers (Arduino IDE)
1. **Board Packages:**
   * Install `esp32` by Espressif Systems (version $\ge 2.0.14$).
2. **Compilation Settings for ESP32-C3 SuperMini:**
   * Board: `ESP32C3 Dev Module`
   * USB CDC On Boot: `Enabled`
   * Flash Size: `4MB`
3. **Required Libraries on the ESP32 Gateway:**
   * `U8g2` (OLED SH1106 display driver)
   * `PubSubClient` / `esp_mqtt_client` (built-in ESP32 Core MQTT Client)
   * `Wire`, `WiFi`, `WiFiUdp` (built-in libraries)

### 1.2. Signal Processing Environment (MATLAB)
* Requires **MATLAB R2020a** or later.
* Required Toolboxes:
  * *Signal Processing Toolbox* (for IIR Butterworth filtering and MWI numerical integration).
  * *Instrument Control Toolbox* (for USB Serial communication).

---

## 📝 2. CODING CONVENTIONS

1. **Sampling Period & Real-Time Constraints (C++ / Arduino):**
   * The ECG sampling frequency must remain fixed at **$250\text{ Hz}$ ($4.0\text{ ms}$)**. Never use blocking `delay()` calls inside signal acquisition loops.
   * MPU-6050 I2C communication must always configure `Wire.setTimeOut(20)` to prevent CPU lockups if a wire loosens.
2. **MATLAB Signal Processing Standards:**
   * All IIR digital filters operating in block-processing mode must preserve delay state variables $\mathbf{z}_{bp}$ to eliminate transient edge ringing.
   * Always use a `median()` filter when computing heart rate from RR intervals to reject EMG muscle artifacts or sudden motion spikes.

---

## 🔀 3. PULL REQUEST (PR) WORKFLOW

1. **Fork** this repository to your GitHub account.
2. Create a feature or bugfix branch:
   ```bash
   git checkout -b feature/new-feature-name
   ```
3. Commit changes using clear Conventional Commits messages:
   * `feat: add vibration alert threshold`
   * `fix: resolve mpu6050 i2c timeout issue`
   * `docs: update hardware pinout diagram`
4. Push your branch to GitHub and open a **Pull Request (PR)** targeting the `main` branch.
5. Clearly describe the motivation for the change, experimental verification results, and comparison plots if applicable.

---

## ⚕️ 4. BIOMEDICAL ETHICS COMMITMENT
* This project is developed strictly for academic, research, and educational purposes. All experimental ECG recordings must be collected with the informed consent of the participant and under strict electrical safety precautions (battery power or battery-powered laptop USB only).
