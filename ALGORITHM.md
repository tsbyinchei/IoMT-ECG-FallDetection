# 📐 Mathematical Foundations & Algorithms
## Project: "Design of an IoT System for Remote ECG, Body Temperature Monitoring, and Fall Detection for the Elderly at Home"

This document details the mathematical foundations of the core algorithms used for ECG monitoring and fall detection for the elderly:
1. **Complete Pan-Tompkins Algorithm (Real-Time R-Peak Extraction & HRV Analysis)**
2. **Multi-Phase Fall Dynamic Verification Algorithm**

---

## 🫀 1. PAN-TOMPKINS R-PEAK DETECTION ALGORITHM

The Pan-Tompkins algorithm (1985) is the gold standard in ECG signal processing for QRS complex extraction. The input signal is a discrete sequence $x[n]$ sampled at $F_s = 250\text{ Hz}$ ($T = 4\text{ ms}$).

```
  x[n] ──> [ 1. Bandpass ] ──> [ 2. Derivative ] ──> [ 3. Squaring ] ──> [ 4. MWI ] ──> [ 5. Adaptive Threshold ] ──> R-Peak
            (5 - 15 Hz)         (Slope accent)        (Nonlinear)         (38 samples)    (380ms Refractory)
```

### Step 1: Digital Bandpass Filter (5–15 Hz)
Objective: Remove respiratory baseline wander ($< 0.5\text{Hz}$), 50Hz AC powerline interference, and EMG muscle artifacts ($> 30\text{Hz}$).
Z-domain transfer function:
$$H_{BP}(z) = H_{LP}(z) \cdot H_{HP}(z)$$

In MATLAB, the filter is designed as a 2nd-order IIR Butterworth bandpass filter over $[5\text{Hz}, 15\text{Hz}]$.  
To ensure signal continuity across 25-sample blocks ($100\text{ms}$), the filter preserves the delay state vector $\mathbf{z}_{bp}$:
$$[y[n], \mathbf{z}_{bp}] = \text{filter}(b, a, x[n], \mathbf{z}_{bp})$$

### Step 2: Five-Point First Derivative
Accentuates the steep slope of the QRS complex while attenuating low-frequency P and T waves:
$$y[n] = \frac{1}{8T} \left( 2x[n] + x[n-1] - x[n-3] - 2x[n-4] \right)$$
Z-domain transfer function:
$$H(z) = \frac{1}{8T} \left( 2 + z^{-1} - z^{-3} - 2z^{-4} \right)$$

### Step 3: Nonlinear Squaring Function
Converts all negative values to positive and nonlinearly amplifies high-slope QRS peaks relative to the baseline:
$$y[n] = \left( x[n] \right)^2$$

### Step 4: Moving Window Integrator (MWI)
Extracts QRS complex width and integrates waveform energy. The window width $N$ is chosen as $38\text{ samples} \approx 150\text{ ms}$ (matching the maximum physiological duration of a human QRS complex):
$$y[n] = \frac{1}{N} \sum_{k=0}^{N-1} x[n - k]$$

### Step 5: Dual Adaptive Thresholds & Physiological Refractory Period
* **Updating Signal Peak ($SPKI$) and Noise Peak ($NPKI$) estimates:**
  $$SPKI = 0.125 \cdot PEEK + 0.875 \cdot SPKI$$
  $$NPKI = 0.125 \cdot PEEK + 0.875 \cdot NPKI$$
* **Adaptive Decision Threshold ($Threshold$):**
  $$Threshold = NPKI + 0.25 \cdot (SPKI - NPKI)$$
* **Physiological Refractory Period:**  
  After detecting an R-peak, human myocardium cannot immediately depolarize again (absolute refractory period). The algorithm locks peak detection for **$380\text{ ms}$ ($95\text{ samples} @ 250\text{Hz}$)**, eliminating T-wave oversensing.
* **RR Median Filter:**
  $$BPM = \frac{60}{\text{median}(RR_{valid})}$$

### Step 6: Heart Rate Variability (HRV) & Poincaré Plot Analysis
* **Standard Deviation of NN Intervals (SDNN):**
  $$SDNN = \sqrt{\frac{1}{K-1} \sum_{i=1}^K (RR_i - \overline{RR})^2}$$
* **Root Mean Square of Successive Differences (RMSSD):**
  $$RMSSD = \sqrt{\frac{1}{K-1} \sum_{i=1}^{K-1} (RR_{i+1} - RR_i)^2}$$
* **Poincaré Plot Geometric Indices ($SD_1, SD_2$):**
  $$SD_1 = \sqrt{\frac{1}{2} \text{Var}(RR_n - RR_{n+1})}, \quad SD_2 = \sqrt{\frac{1}{2} \text{Var}(RR_n + RR_{n+1})}$$
  Where $SD_1$ quantifies short-term beat-to-beat variability (parasympathetic activity) and $SD_2$ quantifies long-term variability (sympathetic & parasympathetic balance).

### Step 7: Power Spectral Density (Welch's Method)
The signal is segmented into $K$ overlapping blocks of length $L$ with $50\%$ overlap and a Hamming window $w[n]$:
$$\hat{P}_{Welch}(f) = \frac{1}{K} \sum_{k=1}^K \frac{1}{F_s \sum_{n=0}^{L-1} w^2[n]} \left| \sum_{n=0}^{L-1} x_k[n] w[n] e^{-j 2\pi f n / F_s} \right|^2$$
The PSD verifies that energy is concentrated in the $5 - 15\text{Hz}$ QRS band while 50Hz mains noise and $< 0.5\text{Hz}$ baseline drift are suppressed.

---

## 🤸 2. 3-PHASE FALL DETECTION ALGORITHM

### 2.1. Signal Magnitude Vector (SMV)
Acceleration is normalized independently of sensor mounting orientation:
$$SMV[n] = \sqrt{a_x[n]^2 + a_y[n]^2 + a_z[n]^2}$$
Under stationary Earth gravity: $SMV \approx 1.0g$.

### 2.2. 3-Phase Dynamic Verification

```
                   Floor Impact
                   (Peak >= 2.5g)
                         ▲
                        / \
                       /   \
  SMV = 1.0g ─────────      \
              \      /       \────────── Immobility (σ < 0.15g for >= 2s)
               \    /                    Trunk Tilt Angle > 60°
                ▼  /
             Free-Fall
            (SMV < 0.6g)
```

1. **Phase 1 (Free-Fall):** Loss of balance causes near-zero gravity $\to$ $SMV < 0.6g$ lasting $100\text{ms} - 250\text{ms}$.
2. **Phase 2 (Impact):** Body strikes the floor $\to$ peak impact force $SMV \ge 2.5g - 3.5g$.
3. **Phase 3 (Post-fall Inactivity & Tilt):**
   * *Immobility:* After impact, the patient lies still for $\ge 2\text{ seconds}$:
     $$\sigma_{SMV} = \sqrt{\frac{1}{M}\sum_{k=1}^M (SMV_k - \mu)^2} < 0.15g$$
   * *Posture Change:* Trunk angle relative to pre-fall vertical vector exceeds $60^\circ$:
     $$\theta_{tilt} = \arccos\left( \frac{\mathbf{g}_{pre} \cdot \mathbf{g}_{post}}{\|\mathbf{g}_{pre}\| \|\mathbf{g}_{post}\|} \right) > 60^\circ$$
   * Effectively rejects false positives from sitting down quickly or jumping onto a bed.

---

## 📚 REFERENCES
1. **Pan, J., & Tompkins, W. J. (1985).** A real-time QRS detection algorithm. *IEEE Transactions on Biomedical Engineering*, (3), 230-236.
2. **Circuit Digest (2024).** IoT Elderly Fall Detection System with WhatsApp Alert.  
   Open-source repository: [https://github.com/Circuit-Digest/Elderly-Fall-Detection-System](https://github.com/Circuit-Digest/Elderly-Fall-Detection-System) (`Tilt Angle` and `Gyroscope` immobility verification).
