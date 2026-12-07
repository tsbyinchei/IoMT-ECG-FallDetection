# 🛡️ Security & Biomedical Safety Policy
## Project: "Design of an IoT System for Remote ECG, Body Temperature Monitoring, and Fall Detection for the Elderly at Home"

This document defines the network security policies and biomedical electrical safety guidelines for the IoT system for remote ECG, body temperature monitoring, and fall detection for the elderly at home.

---

## ⚕️ 1. BIOMEDICAL ELECTRICAL SAFETY GUIDELINES

> ⚠️ **CRITICAL WARNING:** The AD8232 module connects Ag/AgCl electrodes directly to the human skin; therefore, strict compliance with biomedical electrical safety (**IEC 60601-1**) is the highest priority!

1. **Safe Power Isolation:**
   * **Mandatory:** Power the ESP32-C3 Sensor Node **exclusively** using a **mini 5V Power Bank**, a Li-Po/Li-Ion battery ($3.7\text{V}\text{--}4.2\text{V}$), or the USB port of a laptop **running strictly on internal battery** (unplugged from $220\text{V}$ AC mains).
   * **Strictly Prohibited:** Never power the ESP32 from a wall phone charger or a desktop/laptop plugged into $220\text{V}$ AC mains without a certified Medical Galvanic Isolation barrier, to eliminate any risk of high-voltage leakage current through the electrodes.
2. **Intended Use Disclaimer:**
   * This project is designed for academic study, scientific research, and prototyping. It must not be used as a substitute for certified clinical diagnostic equipment in Intensive Care Units (ICU) without regulatory clearance (Ministry of Health / FDA / CE).

---

## 🔒 2. IoMT NETWORK & DATA SECURITY POLICY

1. **Local Wi-Fi UDP Socket:**
   * The `BIOMED_GW` SoftAP operates on an isolated local subnet (`192.168.4.x`), keeping raw UDP physiological packets between the C3 Node and the Gateway isolated from external networks.
2. **Cloud MQTT Stream Security via Cloudflare Tunnel (WSS):**
   * Telemetry transmitted from the ESP32 Gateway to the EMQX broker over the Internet is encapsulated in **WebSocket Secure (WSS)** on port **443** using Cloudflare global TLS/SSL certificates.
   * Prevents Man-in-the-Middle (MITM) attacks, eavesdropping, and ECG packet tampering on public networks.
   * Password-based authentication is enforced on EMQX so only authorized devices can Publish / Subscribe.
3. **Secrets & API Token Management:**
   * All Telegram Bot Tokens (`TELEGRAM_BOT_TOKEN`), Zalo Bot Tokens (`ZALO_BOT_TOKEN`), Chat IDs, and Wi-Fi/MQTT credentials are stored strictly in local ignored files:
     * `ESP32/secrets.h`
     * `MATLAB/config_private.m`
   * These files are listed in `.gitignore` so they are **never pushed to GitHub or leaked publicly**.
   * Public template files `secrets_example.h` and `config_example.m` with placeholder values are provided for configuration reference.
4. **Emergency Alert Channel Security (Telegram & Zalo):**
   * Communication between the ESP32 Gateway / MATLAB and the Telegram Bot API / Zalo Bot Platform API is conducted exclusively over HTTPS (TLS Port 443).

---

## 🚨 3. REPORTING VULNERABILITIES

If you discover any software vulnerability, protocol flaw, or hardware safety risk:
* Please **do not disclose it publicly** in GitHub Issues.
* Contact the author directly:
  * **Author:** TsByinChei
  * **GitHub:** [@tsbyinchei](https://github.com/tsbyinchei)
  * **Email:** [contact@tsbyin.dev](mailto:contact@tsbyin.dev) • [tsbyinchei@gmail.com](mailto:tsbyinchei@gmail.com)
* We will review, verify, and release a security patch as soon as possible.
