# Welcome to the pi UPS Monitoring Scripts Wiki!
<div align="center">
<img width="400" height="399" alt="image" src="https://github.com/user-attachments/assets/2efd4e6b-fc58-4bab-a8fa-c32fe8452ff6" /></div>

### This wiki provides detailed documentation for the Raspberry Pi UPS Monitoring Scripts, which are essential for maintaining the stability and reliability of your projects. Here you'll find comprehensive setup guides, usage examples, and troubleshooting tips to help you get the most out of these scripts.

## x728v1.2/3 [geekworms] and hatc-c for pizero (waveshare) currently worked on -2025
---
### What's Inside:

* **[Getting Started](https://github.com/piklz/pi_ups_monitors/wiki/Getting-Started)**: A quick guide to setting up the script for the first time.
* **[Running as a Service](https://github.com/piklz/pi_ups_monitors/wiki/Running-as-a-Service)**: How to set up the script to run automatically in the background.
* **[FAQ](https://github.com/piklz/pi_ups_monitors/wiki/FAQ)**: Answers to frequently asked questions about the script and UPS HATs.
* **[Geekworm X728 v1.2 Documentation](https://wiki.geekworm.com/X728#X728_V1.3)**: Detailed instructions and insights for the Geekworm HAT.
* **[Waveshare PiZero-HAT-C Documentation](https://www.waveshare.com/wiki/UPS_HAT_(C))**: A dedicated guide for users with the Waveshare HAT.
---
# Presto UPS Monitor: Ultimate Power Guardian for Raspberry Pi ⚡️

## The Smart Brain for X728 and Waveshare UPS HAT (C)

The **Presto UPS Monitor** is a lightweight, intelligent software solution that enhances the **Geekworm X728** and **Waveshare UPS HAT (C)** (for Raspberry Pi Zero) UPS systems. It ensures uninterrupted power, prevents data corruption, and extends battery life by seamlessly integrating the shared **INA219**, **S8261**, and **FS8205** chipsets with real-time monitoring and smart notifications.

---

## ✨ Key Features

### Shared Strengths
- **🔋 Precise Battery Monitoring**: Both HATs use the **TI INA219** sensor (via I2C) to track voltage, current, and accurate battery percentage.
- **🛡️ Robust Battery Protection**: The **S8261** (protection IC) and **FS8205** (MOSFET) ensure safe charging and low-voltage cutoffs (~3.0V) to prevent battery damage.
- **🔔 Instant Notifications**: Sends alerts via [ntfy.sh](https://ntfy.sh) for AC power loss, low battery (e.g., 5%), or charging status changes.
- **✅ Graceful Shutdown**: Triggers safe shutdowns at configurable thresholds, preventing SD card corruption.

### X728 (Geekworm) Features
- **🔌 High-Capacity Power**: Delivers **5.1V 8000mA** output via XH2.54mm or 40-pin header, ideal for power-hungry Pi setups.
- **🔧 Advanced GPIO Control**: Uses **GPIO5/12/26** for power management, **GPIO6** for AC loss detection, and **GPIO20** for buzzer alerts (V2.1+).
- **⏰ RTC Support**: Integrates real-time clock for timekeeping during power loss.

### Waveshare UPS HAT (C) Features
- **🔌 Versatile Charging**: Supports **USB-C** and **5V DC** inputs with **ETA6003** for fast 3A charging and **TPS61088** for efficient 5V boost.
- **📍 Pi Zero Optimized**: Uses pogo pins for compact, solderless connection to Raspberry Pi Zero, with ~7-hour standby on a 1000mAh Li-Po.
- **🔗 Dynamic Path Management**: Seamlessly switches between battery and external power for continuous operation.

### Combined Capabilities
- **🔗 Stacking Compatibility**: Both HATs support 40-pin header stacking with X-series boards (e.g., X825/X857) for enhanced storage and backup.
- **🛡️ Enhanced Reliability**: Combines X728’s RTC and buzzer with HAT C’s efficient power path for resilient, long-lasting UPS performance.

---

## 🚀 How It Works

The Presto UPS Monitor unifies the X728 and Waveshare UPS HAT (C) into a robust UPS solution:

- **Software Layer**: Monitors battery status via I2C, initiates graceful shutdowns (using X728’s GPIO or HAT C’s low-voltage triggers), and sends notifications for power events.
- **Hardware Layer**: Leverages shared **S8261/FS8205** BMS for hard power cuts (~3.0V) and combines X728’s high-capacity output with HAT C’s fast charging and Pi Zero optimization.

Get ultimate Raspberry Pi power protection with X728 and Waveshare UPS HAT (C)! ⚡️