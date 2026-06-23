# HiBy R3 Pro II Mod 🎧

Welcome to the **HiBy R3 Pro II Mod** project! Following the success and community feedback of the [HiBy R1 Mod](https://github.com/bidhata/Hiby-R1-Mod), this repository is dedicated to pushing the limits of the **HiBy R3 Pro II** (Gen 2) portable music player.

The goal is to provide a collection of firmware patches, UI enhancements, and system optimizations to make this compact powerhouse even better.

---

## 🚀 The Mission: Support the Development

To start the development and testing of these mods, I need the actual hardware. I am currently raising funds to purchase a **HiBy R3 Pro II** device. 

### **Target: $200 USD** 🎯
Your support will directly fund the purchase of the device for reverse engineering and firmware testing.

💖 **[Sponsor me on GitHub](https://github.com/sponsors/bidhata)**

---

## 📱 About the Device: HiBy R3 Pro II

The HiBy R3 Pro II is a significant step up in the ultra-portable DAP category, featuring a refined Linux-based HiBy OS and dual DAC architecture.

### **Technical Specifications**
| Component | Details |
| :--- | :--- |
| **SoC** | Ingenic X1000E / X1600E (Dual-core MIPS) |
| **DAC** | Dual ESS Sabre ES9219C |
| **Operating System** | HiBy OS (Custom Embedded Linux) |
| **Amplification** | Balanced 4.4mm & Single-ended 3.5mm |
| **Output Power** | Up to 380mW @ 32Ω (Balanced) |
| **Display** | 3.2" Touchscreen (320 x 480) |
| **Connectivity** | Wi-Fi (Tidal/Qobuz), Bluetooth 5.1 (LDAC/aptX), MQA 16X |

---

## 🛠 Planned Modifications (The Roadmap)

Building on the foundation of the HiBy R1 Mod, I aim to implement and refine several features for the R3 Pro II:

### **1. System & Performance**
- [ ] **ADB Access:** Unlock root shell access for deep system exploration.
- [ ] **Battery Optimization:** Disable unnecessary background loggers (`batd`) and animations to extend playback life.
- [ ] **Fast Boot/Scan:** Optimize library scanning and database management.
- [ ] **Increased Track Limit:** Bump the system limit from 50,000 to **65,000+** tracks.
- [ ] **LED Control:** Options to disable the red LED breathing animation during standby.

### **2. UI & UX Enhancements**
- [ ] **Custom Fonts:** Replace stock fonts with modernized, high-readability options (like Roboto or Inter).
- [ ] **Typography Fix:** Fix the notorious "apostrophe spacing" bug found in stock HiBy fonts.
- [ ] **Sorting Patch:** Fix library sorting to ignore articles (The, A, An) and handle special characters correctly.
- [ ] **Minimum Brightness:** Lower the floor for comfortable night-time listening (e.g., floor 5 -> 1).
- [ ] **Theme Engine:** Modernize icons and layout `.view` files for a cleaner interface.

### **3. Audio & Connectivity**
- [ ] **Volume Cap Removal:** Unlock hardware gain tables for maximum transparency (0 dB true max).
- [ ] **SBC XQ Support:** Enable high-bitrate SBC (up to 500+ kbps) for better Bluetooth audio quality.
- [ ] **Native Feature Unlocks:** Enable hidden features like **Internet Radio** (for English locales), Car Mode, and Standby menus.
- [ ] **Parametric EQ (PEQ):** Refine or migrate high-end audio engine features for precise tuning beyond MSEB.
- [ ] **USB DAC Enhancements:** Optimize stability and latency when using the device as a desktop DAC.

---

## 🔄 Comparison: R1 vs. R3 Pro II
| Feature | HiBy R1 | HiBy R3 Pro II |
| :--- | :--- | :--- |
| **DAC** | CS43131 | Dual ES9219C |
| **Balanced Out** | No | Yes (4.4mm) |
| **Streaming** | Yes (Tidal/Qobuz) | Yes (Tidal/Qobuz) |
| **Screen** | 2.45" | 3.2" |

The R3 Pro II provides a much more robust platform for audio enthusiasts, and with custom modifications, it can rival DAPs at twice its price point.

---

## ⚠️ Disclaimer
*Modifying your device firmware carries risks. I am not responsible for bricked devices, lost data, or voided warranties. Proceed with caution and always keep a backup of your original firmware.*

---

## 🙌 Credits & Community
This project is inspired by the global HiBy modding community. If you are a developer or an enthusiast, feel free to open an Issue or PR once the development phase begins!

**Stay tuned for updates!**
