# Welcome to the pi UPS Monitoring Scripts Wiki!
<div align="center">
<img width="400" height="399" alt="image" src="https://github.com/user-attachments/assets/2efd4e6b-fc58-4bab-a8fa-c32fe8452ff6" /></div>

### This wiki provides detailed documentation for the Raspberry Pi UPS Monitoring Scripts, which are essential for maintaining the stability and reliability of your projects. Here you'll find comprehensive setup guides, usage examples, and troubleshooting tips to help you get the most out of these scripts.

## x728v1.2/3 [geekworms] and hatc-c for pizero (waveshare) currently worked on -2025
---

# Presto UPSc Monitor: Your Raspberry Pi's Power Guardian ⚡️

## The Smart Brain for Your Raspberry Pi UPS HAT C

The **Presto UPSc Monitor** is a lightweight, robust, and intelligent software solution designed to be the "software brain" for your Raspberry Pi UPS HAT C. It ensures your Raspberry Pi stays protected during power loss by monitoring battery health, triggering graceful shutdowns, and sending real-time notifications to keep you informed.

This script bridges the gap between hardware and software, providing critical power management to prevent data corruption and extend your battery's lifespan.

---

## ✨ Key Features

- **🔌 Intelligent Power Monitoring**  
  Continuously tracks voltage, current, and wattage in real-time using the INA219 sensor.

- **🔋 Accurate Battery Status**  
  Calculates precise battery percentage and estimates remaining runtime for better planning.

- **🔔 Critical Notifications**  
  Sends instant alerts to your phone via [ntfy.sh](https://ntfy.sh) when:
  - Power is unplugged
  - Power is reconnected
  - Low-battery state is detected

- **✅ Robust Graceful Shutdown**  
  Initiates a safe, timed shutdown of your Raspberry Pi at a configurable low-battery threshold, protecting your data.

- **🛡️ Resilience**  
  Built with a systemd watchdog and network retry mechanism to ensure reliable service and notifications.

---

## 🚀 How It Works: A Two-Stage Power Protection Strategy

The Presto UPSc Monitor and your UPS HAT C work together to provide a robust two-stage defense against power loss, ensuring your Raspberry Pi remains safe and operational.

### **Stage 1: Graceful Software Shutdown**
- The script continuously monitors the INA219 chip for battery status.
- When the battery drops to the configured **5% threshold**, it:
  - Sends a **"60-second warning"** notification via ntfy.sh.
  - Initiates a graceful shutdown of the Raspberry Pi's operating system to safely save your data.

### **Stage 2: Hardware Safety Net**
- The UPS HAT's **S8261 and FS8205 chips** act as a Battery Management System (BMS).
- If the battery voltage reaches a critically low level (~3.0V), the hardware triggers a **hard power cut** to protect the battery from permanent damage.
- The Presto UPSc Monitor aims to **prevent Stage 2** by ensuring a graceful shutdown in Stage 1.
- ..meaning it will save your sd card from abrupt shutdown ;corrupting it and possible losing whats on it .And the built-in bms will shut the hat-c down to save the lipo battery. When [the eventual] power is restored , hat-c will boot up the pizero again and hopefully due to a graceful shutdown ,they'll be  less chances of a borked OS and the system will boot up fine,continuing the battery sampling and if ntfy's enabled ,will send out messages if anything occurs again.

---

## 💡 Why Presto UPSc Monitor?
This script transforms your UPS HAT C into a fully intelligent power management system. By combining real-time monitoring, smart notifications, and reliable shutdowns, it ensures your Raspberry Pi is always protected, even in the most unpredictable power scenarios.

Get started today and give your Raspberry Pi the power protection it deserves! ⚡️

### What's Inside:

* **[Getting Started](https://github.com/piklz/pi_ups_monitors/wiki/Getting-Started)**: A quick guide to setting up the script for the first time.
* **[Running as a Service](https://github.com/piklz/pi_ups_monitors/wiki/Running-as-a-Service)**: How to set up the script to run automatically in the background.
* **[FAQ](https://github.com/piklz/pi_ups_monitors/wiki/FAQ)**: Answers to frequently asked questions about the script and UPS HATs.
* **[Geekworm X728 v1.2 Documentation](https://wiki.geekworm.com/X728#X728_V1.3)**: Detailed instructions and insights for the Geekworm HAT.
* **[Waveshare PiZero-HAT-C Documentation](https://www.waveshare.com/wiki/UPS_HAT_(C))**: A dedicated guide for users with the Waveshare HAT.