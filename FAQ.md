# Frequently Asked Questions (FAQ)

### 1.⚙️ How does the script work? 

The script operates by reading real-time data from your UPS HAT's internal chip. Both the **Geekworm X728** and **Waveshare UPS HAT (C)** use an I2C communication protocol to provide information like battery voltage, charging status, and power supply state.

-   **Continuous Monitoring**: The script runs in a loop, constantly checking these values.
-   **Automated Shutdown**: When the battery voltage drops below a safe threshold, the script triggers a graceful shutdown command to protect your data from corruption due to sudden power loss.
-   **Notifications**: If an issue is detected, such as a power outage or a low battery, the script can send a notification to your phone or desktop via the Ntfy service, alerting you to the problem.

### 2.🎩 What's the difference between the two HATs?

While both HATs serve a similar purpose, there are key differences in their design and operation that the script accounts for.

-   **Waveshare UPS HAT (C)**: This is a compact UPS designed specifically for the Raspberry Pi Zero series. It uses a single-cell Li-ion battery and is ideal for small, low-power projects. [Find official documentation here.](https://www.waveshare.com/wiki/UPS_HAT_(C))
-   **Geekworm X728 v1.2**: This is a more robust solution for larger Raspberry Pi models like the Pi 5. It supports two 18650 batteries for a longer backup time and provides more power output for demanding projects. [Find official documentation here.](https://wiki.geekworm.com/X728#X728_V1.3)

The monitoring scripts is specifically designed to handle the different data outputs and power management protocols of each HAT.


### 3.🔋 What's the average run-time when on battery only ?
For my 7000mAh pack (2 × 3500mAh Efest 18650 cells in series HIGH CURRENT DISCHARGE(20A), 7.4V nominal) on the X728 V1.2 HAT, under peak load (Docker build), the Raspberry Pi 5 will run for approximately:

```4 hours and 26 minutes at 90% efficiency (10% loss).```

```3 hours and 57 minutes at 80% efficiency (20% loss).```

When just running one python script and no major peripherals added + wifi off (eg. just the presto_x728 monitor script) it can be 5-7 hours! Depends on the quality of your batteries and what your pi has running on it ! 


### HAT-c problem solving 
Problem | Reason | Solution
-- | -- | --
I didn't get a notification when power was lost. | The network connection dropped just as the power went out. | The script's retry mechanism gives it a second chance to send the message. Check your journalctl logs for [ERROR] messages.
My Pi crashed and corrupted my SD card. | Your script didn't have enough time to complete a graceful shutdown before the HAT's hardware protection kicked in. | You need to adjust your low-battery threshold in the --args options to a higher percentage, like 5-8%, to give it more time.



