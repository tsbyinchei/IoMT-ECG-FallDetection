# 🌐 IoMT Realtime Telehealth Dashboard
## Project: "Design of an IoT System for Remote ECG, Body Temperature Monitoring, and Fall Detection for the Elderly at Home"

A medical-grade Progressive Web App (PWA) for real-time IoMT monitoring, connecting via WebSocket Secure (WSS TLS 1.3) at: [https://iomt.tsbyin.dev](https://iomt.tsbyin.dev).

---

## 🚀 Key Technical Features (v1.9)

### 1. 60 FPS ECG Oscilloscope (Phosphor Sweep Rendering)
* **Medical Phosphor Sweep:** Simulates clinical hospital ECG monitors with smooth 60 FPS rendering and zero UI stutter.
* **$250\text{ Hz}$ Biomedical Sampling:** Receives 25 samples per $100\text{ ms}$ from the ESP32 Gateway, rendering crisp P-QRS-T waveforms with a $26\text{px}$ sweep erase gap.
* **Dynamic Auto-Gain Envelope:** Automatically scales to the patient's signal amplitude, with a noise-floor clamp to prevent static amplification when electrodes are disconnected.
* **Medical Sweep Cursor:** Glowing neon green (`#00ff88`) gradient sweep bar with a white laser leading point.

### 2. Integrated Clinical Telemetry HUD Strip
Replaces fragmented legacy cards with a unified ICU-style telemetry strip:
* **Visual Pulse LED (`#heartPulse`):** Pulses red synchronously with each detected QRS beat, paired with Web Audio API heartbeat beeps.
* **Clinical Temperature Ribbon (`#tempNeedle`):** Visualizes skin temperature from the DS18B20 sensor ($30^\circ\text{C}\text{--}42^\circ\text{C}$) with fever ($\ge 37.5^\circ\text{C}$) and hypothermia ($< 35.0^\circ\text{C}$) thresholds.
* **Dual-Zone Acceleration Gauge (`#smvGauge`):** Displays Signal Magnitude Vector $SMV = \sqrt{a_x^2 + a_y^2 + a_z^2}$ ($0\text{--}4.0g$) with a $2.5g$ fall impact threshold marker.
* **Telemetry Mini Sub-Strip:** Tracks received ECG packets, fall event counts, emergency alarm triggers, and connection latency.

### 3. Mobile Drawer System & Stacking Context Isolation
* **Responsive Breakpoints:**
  - **Desktop (> 1024px):** Horizontal action bar in the header.
  - **Mobile & Tablet ($\le 1024\text{px}$):** Collapses smoothly into a right-hand slide-over Drawer using CSS Hardware Acceleration.
* **Stacking Context Isolation:**
  - Strict z-index hierarchy: `.top-nav` (`z-index: 100000 !important`), `.nav-action-group` (`z-index: 100001 !important`), and `.drawer-backdrop` (`z-index: 99990 !important`).
  - Uses a flat dark overlay `rgba(0, 0, 0, 0.72)` instead of `backdrop-filter: blur(4px)` on mobile so the drawer remains 100% sharp and readable.
* **Adaptive Resize Sync:** Automatically closes the mobile drawer when resizing back to Desktop (>1024px) and resizes the Canvas via `requestAnimationFrame(resizeCanvas)`.

### 4. Tri-Mode Operation
* **Live MQTT Stream Mode:** Connects to the ESP32 Gateway over `wss://mqtt.tsbyin.io.vn/mqtt` (TLS 1.3) with automatic reconnection.
* **Math Simulator Demo Mode:** Generates synthetic P-QRS-T waveforms and simulated fall events offline when hardware is unavailable.
* **InfluxDB 60s Fall Event Replay Mode:** Queries InfluxDB v2 REST API (`/api/v2/query`) to replay 60-second fall event recordings (30s pre-fall + 30s post-fall) at $250\text{ Hz}$ with play/pause/seek controls.

### 5. Emergency Alarm & Remote Mute
* **Emergency Alarm Siren:** Triggers a flashing red alert banner and high-decibel Web Audio API siren when a fall ($SMV \ge 2.8g$) is detected.
* **Remote Mute:** Publishes an MQTT command to `biomed/gateway/cmd` to silence the Active Buzzer on the ESP32 Gateway remotely.
* **Fail-Safe Reset:** Automatically re-arms the buzzer once the patient recovers or the event concludes.

### 6. Progressive Web App (PWA v1.9)
* Supports Add to Home Screen installation on mobile and desktop without an app store.
* Smart Service Worker caching (`sw.js?v=1.9`) for offline resilience.

---

## 🛠️ Deployment & Usage

### Option 1: Local Development
1. Open the `web/` directory in VS Code.
2. Launch with **Live Server** (Port `5500`) or open `index.html` directly in Chrome / Edge.

### Option 2: Cloud Deployment via Ubuntu Server & Cloudflare Tunnel
1. Place the `web/` files in your Nginx web root (or manage via 1Panel on Ubuntu Server).
2. Configure Cloudflare Zero Trust Tunnel to route `iomt.tsbyin.dev` to Nginx's internal HTTP port.
3. Access securely via HTTPS: [https://iomt.tsbyin.dev](https://iomt.tsbyin.dev).
