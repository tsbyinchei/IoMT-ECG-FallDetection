<div align="center">

**🌐 语言 / Language / Ngôn ngữ:** [English](README.md) | [Tiếng Việt](README.vi.md) | **简体中文**

</div>

# 🫀 面向居家老人的远程心电图、体温监测与跌倒预警物联网系统设计
### Dual-MCU IoMT Wearable System: Remote Monitoring of ECG, Body Temperature & Fall Detection for the Elderly at Home

[![Platform](https://img.shields.io/badge/Platform-ESP32%20%7C%20ESP32--C3-blue.svg)](https://www.espressif.com/)
[![Language](https://img.shields.io/badge/Language-C%2B%2B%20%7C%20MATLAB-orange.svg)](https://mathworks.com/)
[![Protocol](https://img.shields.io/badge/Protocols-Wi--Fi%20UDP%20%7C%20MQTT%20%7C%20Serial-green.svg)]()
[![Standard](https://img.shields.io/badge/Standard-ITU--T%20Y.2060%20IoMT-purple.svg)]()
[![Algorithm](https://img.shields.io/badge/Algorithm-Pan--Tompkins%20QRS-red.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 📌 1. 系统概述 (SYSTEM OVERVIEW)

本系统专为**“面向居家老人的远程心电图、体温监测与跌倒预警物联网系统设计”**课题打造，融合了**医疗物联网（IoMT）**架构与**生物医学信号处理（BDSP）**技术：

* **可穿戴传感节点（Wearable Sensor Node）：** 采用低功耗紧凑型 **ESP32-C3 SuperMini（RISC-V 80MHz 节能优化）** 微控制器佩戴于老人胸部，通过 **AD8232** 生物电传感器以 **250 Hz（4ms 周期）** 采样心电信号（ECG），读取 **MPU-6050** 三轴加速度计计算合加速度矢量 $SMV = \sqrt{a_x^2 + a_y^2 + a_z^2}$，并通过 **DS18B20** 监测体表温度。
* **无线封包与低延迟传输：** 每 **100ms 打包 25 帧 ECG 样本** 为 62 字节紧凑二进制结构体（附带 CRC-16-CCITT 校验保护数据完整性），通过本地 **Wi-Fi UDP Socket** 以超低延迟（$< 5\text{ms}$）无线发送至网关。
* **中心边缘网关（IoT Edge Gateway）：** 采用居家部署的 **ESP32 Dev Module（双核 Xtensa）**，自建独立 SoftAP 热点，运行实时 R 波提取算法（Edge BPM），支持通过 BOOT 按键在 **1.3 英寸 OLED SH1106** 屏幕上切换 4 个临床页面，并配备 **Active Buzzer** 有源蜂鸣器实现跌倒与电极脱落声光报警。
* **MATLAB 深度信号处理中心（BDSP Center）：** 实现完整 **Pan-Tompkins** 算法（5–15Hz IIR 数字带通滤波 $\to$ 五点微分 $\to$ 非线性平方 $\to$ 滑动窗口积分 MWI $\to$ 380ms 生理不应期双自适应阈值）、抗肌电干扰（EMG）中值滤波器（Median Filter）、心率变异性分析 HRV（Poincaré 散点图、RMSSD、SD1、SD2）、三阶段跌倒动力学模型以及自动化标准化病历导出（`.mat`）。

---

## 🏛️ 2. 系统架构 (SYSTEM ARCHITECTURE)

系统支持两种灵活的运行模式：

### 🔹 模式 1：本地离线演示模式（Direct Local Demo）
无需外网或外部路由器即可独立运行，适用于实验室快速测试或课堂现场答辩演示。

```
       [ AD8232 ] (ECG - GPIO 1)
       [ DS18B20 ] (体温 - GPIO 4)  
       [ MPU-6050 ] (加速度 - GPIO 6, 7)
                  | (信号线)
                  v
       +----------------------+
       |  节点: ESP32-C3      | (IP: 192.168.4.2)
       |  250Hz 采样 (4ms)    |
       +----------------------+
                  |
                  | Wi-Fi UDP Socket (Port 4210)
                  | (连接热点: BIOMED_GW)
                  v
       +----------------------+
       |  网关: ESP32         | (IP: 192.168.4.1 - SoftAP)
       |  - UDP 数据解包      |
       |  - 边缘 BPM 与滤波   |
       +----------+-----------+
                  |
        +---------+---------+
        |                   |
        v                   v
+---------------+   +---------------+
| OLED SH1106   |   | ACTIVE BUZZER | (跌倒与电极脱落报警蜂鸣器)
| (I2C 128x64)  |   | (GPIO 23)     |
+---------------+   +---------------+
        |
        | UART USB Serial (115200 Baud)
        v
+------------------------------------+
| MATLAB 离线信号处理工作站          |
| - 解析 $DATA 实时串口数据流        |
| - Pan-Tompkins R 波峰检测          |
| - 2.5g 阈值跌倒动力学检测          |
| - 导出 ECG_Patient_Record.mat      |
+------------------------------------+
```

---

### 🔹 模式 2：符合 ITU-T Rec. Y.2060 标准的云端 IoMT 架构（Server / Cloud）
```
+===================================================================================+
| 4. 应用层 (Application Layer)                                                     |
|    - Web PWA 监控面板: IoMT Telehealth Monitor (https://iomt.tsbyin.dev)          |
|    - Broker 管理后台: EMQX Console Dashboard                                      |
|    - 多通道即时紧急告警: Telegram Bot (@your_telegram_bot) & Zalo Bot             |
|    - 深度生物医学分析: MATLAB Biomedical Signal Processing Toolbox                |
+===================================================================================+
                                      ▲
                                      │ WSS / HTTPS (Port 443 - Cloudflare Tunnel)
+===================================================================================+
| 3. 服务与运行支持层 (Service & Application Support Layer)                         |
|    - 基础设施: 1Panel 管理的个人 Ubuntu 服务器 (192.168.1.36)                     |
|    - MQTT Broker: EMQX (WebSocket 8083 端口 -> 域名: wss://mqtt.tsbyin.io.vn/mqtt)|
|    - 数据桥接服务: tools/mqtt_to_influxdb.py (Docker Bridge Network)              |
|    - 时序数据库: InfluxDB v2 (存储 250Hz ECG、体温、SMV 与 60 秒跌倒回放)         |
|    - 传输安全与证书: Cloudflare Zero Trust SSL/TLS 1.3 Tunnel                     |
+===================================================================================+
                                      ▲
                                      │ MQTT WSS / TCP (Wi-Fi / 4G 热点)
+===================================================================================+
| 2. 网络层 (Network Layer)                                                         |
|    - 网关: ESP32-WROOM-32 (AP + STA 双模 Wi-Fi)                                   |
|      + AP 模式: BIOMED_GW (本地 UDP 通信 192.168.4.1)                             |
|      + STA 模式: 通过 wss://mqtt.tsbyin.io.vn/mqtt 推送数据至云端                 |
|      + 底层客户端: Native esp_mqtt_client FreeRTOS 多线程任务                     |
|    - 局域网协议: Wi-Fi UDP Socket (Port 4210, 62 bytes/packet)                    |
+===================================================================================+
                                      ▲
                                      │ UDP 数据包 (25 样本/包 @ 250Hz)
+===================================================================================+
| 1. 感知设备层 (Device Layer)                                                      |
|    - 采集节点: ESP32-C3 SuperMini (硬件定时器 4ms 精确采样)                       |
|    - 生物医学传感器 (Sensors):                                                    |
|      + AD8232: 模拟单导联 ECG 心电采集 (12-bit ADC)                               |
|      + DS18B20: 体表温度测量 (1-Wire 单总线协议)                                  |
|      + MPU-6050: 三轴加速度计跌倒检测 (I2C 标准 100kHz)                           |
|    - 本地执行器与显示 (Actuators):                                                |
|      + OLED SH1106: 4 页临床监测界面 (含 Cloud WSS 连接状态)                      |
|      + Active Buzzer: 高分贝有源声光报警器                                        |
+===================================================================================+
```

---

## 🔌 3. 硬件接线图 (PINOUT MAPPING)

### 📌 模块 1：可穿戴传感节点 (ESP32-C3 SuperMini)

| 传感器模块 | 模块引脚 | ESP32-C3 SuperMini 引脚 | 技术说明 |
| :--- | :--- | :--- | :--- |
| **公共电源** | VCC / 3.3V | **3.3** | 板载 LDO 稳压 3.3V 供电 |
| **公共接地** | GND | **G (GND)** | 所有传感器共地 |
| **AD8232 (ECG)** | OUTPUT | **GPIO 1 (A1)** | 模拟心电输出信号（12-bit ADC：0–4095） |
| | SDN | **3.3** | 拉高（HIGH）使能芯片工作 |
| | LO- | **GPIO 2** | 负电极脱落检测 |
| | LO+ | **GPIO 3** | 正电极脱落检测 |
| **DS18B20 (体温)** | DATA | **GPIO 4** | 1-Wire 单总线（需接 $4.7\text{k}\Omega$ 上拉电阻至 3.3V） |
| **MPU-6050 (加速度)** | SDA | **GPIO 6** | $I^2C$ 数据线（100kHz） |
| | SCL | **GPIO 7** | $I^2C$ 时钟线 |

> ⚠️ **ESP32-C3 SuperMini 引脚位置提示：** `1 (A1)` 引脚位于**右侧排针自下而上第 2 个引脚**（紧邻 GPIO 0 上方）。

---

### 📌 模块 2：中心边缘网关 (ESP32 Dev Module)

| 外设模块 | 外设引脚 | ESP32 网关引脚 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **电源与接地** | VCC / GND | **3.3V / GND** | 系统供电 |
| **OLED SH1106 1.3"** | SDA | **GPIO 21** | 默认 $I^2C$ 数据线 |
| | SCL | **GPIO 22** | 默认 $I^2C$ 时钟线 |
| **Active Buzzer** | 正极 (+) | **GPIO 23** | 触发报警蜂鸣器（$V_{out} = 3.3\text{V}$） |
| | 负极 (-) | **GND** | 蜂鸣器接地 |
| **BOOT 按键** | 板载按键 | **GPIO 0** | 循环切换 4 个 OLED 临床页面 / 手动消音 |

---

## 📦 4. 通信数据包结构 (DATA PACKET FRAME)

Wi-Fi UDP Socket 采用 62 字节紧凑二进制 `packed struct`（集成 CRC-16 医疗数据完整性校验）：

```cpp
typedef struct __attribute__((packed)) struct_message {
  uint16_t ecgSamples[25];  // 50 bytes: 25 个 12-bit ECG 样本 (250Hz, 100ms 数据)
  float bodyTemp;           // 4 bytes: 体表温度 (°C)
  float smv;                // 4 bytes: 合加速度矢量 SMV (g)
  uint8_t leadsOff;         // 1 byte: 1 = 电极脱落 | 0 = 正常接触
  uint8_t fallDetected;     // 1 byte: 1 = 确认跌倒 | 0 = 正常
  uint16_t crc16;           // 2 bytes: CRC-16-CCITT 校验码
} struct_message;           // 总大小: 严格 62 bytes
```

网关通过串口输出至 MATLAB 的标准 ASCII 帧格式：
```
$DATA,<Temp>,<SMV>,<LeadsOff>,<FallDetected>,<EdgeBPM>,<ECG_0>,...,<ECG_24>\n
```

---

## 🔬 5. 核心信号处理算法 (ALGORITHMS)

### 1. Pan-Tompkins 实时 QRS 波峰检测算法
* **数字带通滤波器（5–15Hz Bandpass Filter）：** 滤除呼吸引起的基线漂移（$< 0.5\text{Hz}$）、50Hz 工频干扰以及肌电噪声（$> 30\text{Hz}$）。MATLAB 端保留滤波器状态向量 `z_bp`，彻底消除 25 样本分块拼接处的边界振铃效应。
* **五点一阶微分（Five-Point Derivative）：** 突出 QRS 波群的陡峭上升斜率：
  $$y[n] = \frac{1}{8T} \left( 2x[n] + x[n-1] - x[n-3] - 2x[n-4] \right)$$
* **非线性平方（Squaring）：** 非线性放大 QRS 能量并将所有采样值转为正值：$y[n] = (x[n])^2$。
* **滑动窗口积分（Moving Window Integrator - MWI）：** 采用 150ms（38 个样本）积分窗口提取波群能量包络。
* **生理不应期锁定（Refractory Period）：** 每次检测到 R 波后锁定 **380ms**（250Hz 下为 95 个样本），100% 防止高耸 T 波被误计为双倍心率。
* **RR 间期中值滤波（Median Filter）：** 对有效 RR 间期（$0.4\text{s} \le RR \le 1.4\text{s}$）取中值计算 BPM，有效剔除早搏及突发肌电伪迹。

### 2. 三阶段跌倒动力学检测算法
* **合加速度矢量（SMV）：**
  $$SMV = \sqrt{a_x^2 + a_y^2 + a_z^2}$$
* **生物力学三阶段模型：**
  1. *自由落体阶段（Free-fall）：* $SMV < 0.6g$ 持续 $100 - 250\text{ms}$。
  2. *冲击碰撞阶段（Impact）：* 触地瞬间冲击峰值超过阈值 $SMV \ge 2.5g$（网关端双阶段验证采用 $2.8g$）。
  3. *跌倒后静止与姿态变化（Post-fall Inactivity）：* 人体倒地静止 $\ge 2\text{s}$（$\sigma(SMV) < 0.15g$），且躯干倾角相对直立状态偏离 $> 60^\circ$（双阶段验证为 $\ge 40^\circ$ 且陀螺仪角速度 $< 45^\circ/\text{s}$）。

---

## 🖥️ 6. OLED 四页临床交互界面 (OLED MULTI-PAGE UI)

按下 ESP32 网关上的 **BOOT (GPIO 0)** 按键即可顺序切换 4 个监控界面：

* **第 1 页（ECG Realtime Wave）：** 实时绘制动态自动量程（Dynamic Auto-ranging）心电波形，显示实时 BPM 与 `[LEAD OFF]` 脱落提示。
* **第 2 页（Clinical Vitals）：** 临床体征汇总面板（心率、体表温度、发热/心动过缓告警）。
* **第 3 页（Motion & Fall Monitor）：** 直观显示 SMV 加速度进度条及累计跌倒次数统计。
* **第 4 页（IoMT System Stats）：** 显示已接收 UDP 数据包总数、SoftAP IP 地址及节点连接状态。
* **紧急弹窗（Emergency Popup）：** 触发跌倒报警时，屏幕闪烁 **`! FALL DETECTED !`** 覆盖当前页面并启动高频蜂鸣器报警。

---

## 🌐 7. Web PWA 远程医疗监控面板 (TELEHEALTH DASHBOARD)

在线访问医疗级 PWA 监控界面：**[https://iomt.tsbyin.dev](https://iomt.tsbyin.dev)**

* **60 FPS 荧光余晖示波器（Phosphor Sweep Oscilloscope）：** 基于原生 HTML5 Canvas 2D 零依赖渲染，模拟医院心电监护仪荧光扫描效果与动态自动增益包络（Dynamic Auto-Gain）。
* **集成临床体征 HUD 条（Clinical Telemetry HUD Strip）：** 集成实时心率脉冲灯 `#heartPulse`、体表温度临床指示条 `#tempNeedle` 与双段式加速度表 `#smvGauge`。
* **移动端抽屉导航与堆叠上下文隔离（Mobile Drawer System）：** 支持桌面端水平工具栏与移动端（$\le 1024\text{px}$）右侧滑出抽屉自适应切换，并采用严格 `z-index` 隔离防止模糊遮罩干扰。
* **InfluxDB 60 秒跌倒回放（60s Fall Event Replay）：** 从 InfluxDB v2 REST API 拉取跌倒前后各 30 秒共 60 秒真实 250Hz 波形进行回放分析。
* **远程消音控制（Remote Mute）：** 通过 MQTT `biomed/gateway/cmd` 主题远程关闭 ESP32 网关蜂鸣器。
* **PWA 离线安装（v1.9）：** 支持添加到桌面（Add to Home Screen）及 Service Worker (`sw.js`) 离线缓存。

---

## 🚀 8. 快速部署与运行指南 (STEP-BY-STEP)

### 第 1 步：烧录传感节点 (ESP32-C3)
1. 打开 Arduino IDE，将 ESP32-C3 连接至电脑串口。
2. 选择开发板：**ESP32C3 Dev Module**（或 ESP32-C3 SuperMini）。
3. 在 Tools 菜单启用：`USB CDC On Boot: Enabled`。
4. 打开 [ESP32C3 Example/ESP32C3 Example.ino](ESP32C3%20Example/ESP32C3%20Example.ino)（或本地开发目录 `ESP32C3/ESP32C3.ino`）并点击 **Upload**。

### 第 2 步：烧录中心网关 (ESP32)
1. 打开 [ESP32 Example/ESP32 Example.ino](ESP32%20Example/ESP32%20Example.ino)（或参照 [ESP32 Example/secrets_example.h](ESP32%20Example/secrets_example.h) 配置 `secrets.h`）：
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
2. 将 ESP32 网关连接至串口（如 COM10）。
3. 选择开发板：**ESP32 Dev Module**，并安装 `U8g2` 库（`esp_mqtt_client` 已内置于 ESP32 Core）。
4. 点击 **Upload** 上传固件。网关启动后将广播 `BIOMED_GW` 热点，连接路由器并通过 Cloudflare Tunnel WSS 同步云端，同时支持 Telegram 与 Zalo 双通道跌倒/心率异常告警。

### 第 3 步：运行 MATLAB 监控与实验分析
1. 参照 [MATLAB/config_example.m](MATLAB/config_example.m) 创建本地密钥配置 `MATLAB/config_private.m`。
2. **模式 1（USB 串口直连）：** 关闭 Arduino Serial Monitor，在 MATLAB 中运行：
   ```matlab
   run('MATLAB/matlab_serial_ecg_processor.m')
   ```
3. **模式 2（云端 MQTT 无线接收）：**
   ```matlab
   run('MATLAB/matlab_mqtt_ecg_processor.m')
   ```
4. 点击红色停止按钮保存 `ECG_Patient_Record.mat` 病历文件。
5. 运行深度分析脚本自动计算 HRV（SDNN、RMSSD、SD1/SD2）并生成 300 DPI 实验图表：
   ```matlab
   run('MATLAB/analyze_patient_record.m')
   ```

### 第 4 步：启动 InfluxDB 桥接服务与 Web 监控面板
1. 启动 MQTT 到 InfluxDB 时序数据桥接脚本：
   ```bash
   python tools/mqtt_to_influxdb.py
   # 或使用 Docker 启动:
   docker compose -f tools/docker/docker-compose-bridge.yml up -d
   ```
2. 在浏览器中打开 **[https://iomt.tsbyin.dev](https://iomt.tsbyin.dev)** 即可查看 60 FPS 实时心电波形与临床体征告警。

---

## 📑 项目文档导航 (DOCUMENTATION DIRECTORY)

| 文档名称 | 类别 | 主要内容说明 | 链接 |
| :--- | :--- | :--- | :--- |
| 📋 **PEC.md** | **技术与临床规范** | ITU-T Y.2060、ANSI/AAMI EC13 标准、ADC/采样率指标、UDP/MQTT 协议及 Li-Po 电池功耗预算。 | 👉 **[查看 PEC.md](PEC.md)** |
| 📖 **SYSTEM_ARCHITECTURE.md** | **系统技术架构** | 面向居家老人的远程心电、体温及跌倒监测 IoT 系统完整架构说明。 | 👉 **[查看 SYSTEM_ARCHITECTURE.md](SYSTEM_ARCHITECTURE.md)** |
| 📐 **ALGORITHM.md** | **数学基础与算法** | Pan-Tompkins (1985) 算法推导（Z 变换、微分、平方、MWI）与三阶段跌倒动力学模型。 | 👉 **[查看 ALGORITHM.md](ALGORITHM.md)** |
| 📖 **REPORT_GUIDE.md** | **课程报告大纲** | 25–30 页 IoT 与生物医学信号处理课程设计标准六章报告结构指南。 | 👉 **[查看 REPORT_GUIDE.md](REPORT_GUIDE.md)** |
| 📜 **LICENSE** | **开源许可证** | MIT 开源许可证（允许自由使用、修改与分发）。 | 👉 **[查看 MIT 许可证](LICENSE)** |
| 🛡️ **SECURITY.md** | **安全与电气规范** | IEC 60601-1 生物医学电气隔离安全建议及 Cloudflare Tunnel MQTT 数据安全策略。 | 👉 **[查看 SECURITY.md](SECURITY.md)** |
| 🤝 **CONTRIBUTING.md** | **贡献指南** | Arduino 固件编码规范、MATLAB 滤波准则及 Pull Request 流程。 | 👉 **[查看 CONTRIBUTING.md](CONTRIBUTING.md)** |
| 📜 **CODE_OF_CONDUCT.md** | **行为准则** | Contributor Covenant v2.1 科研社区行为规范。 | 👉 **[查看 CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)** |
| 💻 **ESP32C3 Example** | **传感节点源码** | 250Hz ECG 采样、MPU-6050 SMV、DS18B20 1-Wire、62 字节 UDP+CRC16 封包及 80MHz 降频节能。 | 👉 **[查看 ESP32-C3 源码](ESP32C3%20Example/ESP32C3%20Example.ino)** |
| 📟 **ESP32 Example** | **网关源码** | SoftAP UDP 服务端、4 页 OLED 界面、BOOT 切换按键、GPIO 23 蜂鸣器及边缘心率滤波。 | 👉 **[查看网关源码](ESP32%20Example/ESP32%20Example.ino)** |
| 📊 **MATLAB Scripts** | **信号处理工作站** | 实时 Pan-Tompkins R 波标记、中值滤波、`.mat` 导出及 HRV 分析。 | 👉 **[查看 MATLAB 目录](MATLAB/)** |
| 🌐 **Web Dashboard** | **实时 Web 监控端** | PWA v1.9 60 FPS 示波器、HUD 体征条、InfluxDB 60s 回放及 Web Audio 警报（[https://iomt.tsbyin.dev](https://iomt.tsbyin.dev)）。 | 👉 **[查看 Web 目录](web/)** |

---

## 👥 作者与版权 (AUTHOR & COPYRIGHT)
* **作者 / 开发者：** **TsByinChei**
* **GitHub：** [@tsbyinchei](https://github.com/tsbyinchei)
* **联系邮箱：** [contact@tsbyin.dev](mailto:contact@tsbyin.dev) • [tsbyinchei@gmail.com](mailto:tsbyinchei@gmail.com)
* **开源协议：** 本项目所有代码与文档均基于 **[MIT License](LICENSE)** 发布（Copyright © 2026 TsByinChei）。

---

## 📚 参考文献与致谢 (ACKNOWLEDGEMENTS & REFERENCES)
1. **Pan-Tompkins QRS 检测算法：**
   * J. Pan and W. J. Tompkins, *"A Real-Time QRS Detection Algorithm,"* IEEE Transactions on Biomedical Engineering, vol. BME-32, no. 3, pp. 230-236, 1985.
2. **跌倒检测与 MPU-6050 倾角验证参考：**
   * 参考开源项目中的倾角（Tilt Angle）与陀螺仪静止检测机制：[Circuit-Digest/Elderly-Fall-Detection-System](https://github.com/Circuit-Digest/Elderly-Fall-Detection-System)。
3. **IoMT 物联网与医疗设备标准：**
   * ITU-T Recommendation Y.2060, *"Overview of the Internet of Things,"* International Telecommunication Union.
   * ANSI/AAMI EC13:2002, *"Cardiac monitors, heart rate meters, and alarms,"* Association for the Advancement of Medical Instrumentation.
