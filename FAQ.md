# Frequently Asked Questions (FAQ)

### 1. How does the script work? ⚙️

The script operates by reading real-time data from your UPS HAT's internal chip. Both the **Geekworm X728** and **Waveshare UPS HAT (C)** use an I2C communication protocol to provide information like battery voltage, charging status, and power supply state.

-   **Continuous Monitoring**: The script runs in a loop, constantly checking these values.
-   **Automated Shutdown**: When the battery voltage drops below a safe threshold, the script triggers a graceful shutdown command to protect your data from corruption due to sudden power loss.
-   **Notifications**: If an issue is detected, such as a power outage or a low battery, the script can send a notification to your phone or desktop via the Ntfy service, alerting you to the problem.

### 2. What's the difference between the two HATs?

While both HATs serve a similar purpose, there are key differences in their design and operation that the script accounts for.

-   **Waveshare UPS HAT (C)**: This is a compact UPS designed specifically for the Raspberry Pi Zero series. It uses a single-cell Li-ion battery and is ideal for small, low-power projects. [Find official documentation here.](https://www.waveshare.com/wiki/UPS_HAT_(C))
-   **Geekworm X728 v1.2**: This is a more robust solution for larger Raspberry Pi models like the Pi 5. It supports two 18650 batteries for a longer backup time and provides more power output for demanding projects. [Find official documentation here.](https://wiki.geekworm.com/X728#X728_V1.3)

The monitoring scripts is specifically designed to handle the different data outputs and power management protocols of each HAT.




### HAT-c problem solving 
Problem | Reason | Solution
-- | -- | --
My Pi isn't shutting down on low battery. | You didn't correctly add the NOPASSWD rule to the sudoers file. | (see below.)Run sudo visudo and ensure the line is correct and not commented out.
I didn't get a notification when power was lost. | The network connection dropped just as the power went out. | The script's retry mechanism gives it a second chance to send the message. Check your journalctl logs for [ERROR] messages.
My Pi crashed and corrupted my SD card. | Your script didn't have enough time to complete a graceful shutdown before the HAT's hardware protection kicked in. | You need to adjust your low-battery threshold in the config.ini file to a higher percentage, like 5%, to give it more time.

# Fixing Raspberry Pi(**using HAT-c UPS**) Not Shutting Down on Low Battery

## Problem
The Raspberry Pi (HAT-c UPS) isn't shutting down on low battery when running the `presto_ups.service` systemd service.

## Reason
The `presto_ups.service` is configured to run as the `pi` user for security reasons. However, the `shutdown` command requires root privileges. Without proper permissions, the script's `sudo shutdown` command hangs indefinitely in the background, preventing a clean power-off.

## Solution
Grant the `pi` user permission to run the `shutdown` command without a password by adding a `NOPASSWD` rule to the `sudoers` file.

### Steps to Fix

1. **Open the `sudoers` file for editing**  
   Run the following command to safely edit the `sudoers` file:

   ```bash
   sudo visudo
   ```

2. **Add the `NOPASSWD` rule**  
   Navigate to the bottom of the file and add the following line:

   ```bash
   pi ALL=(ALL) NOPASSWD: /sbin/shutdown
   ```
if your login isn't default `pi` you can change it here (use cmd `whoami` to find out whos currently logged in)

   **Note**: The path to the `shutdown` command is typically `/sbin/shutdown` on modern Raspberry Pi OS versions.

3. **Save and exit**  
   Save the changes and exit the editor (e.g., in `nano`, press `Ctrl+O`, `Enter`, then `Ctrl+X`).

4. **Restart the service**  
   Restart the `presto_ups.service` to apply the changes:

   ```bash
   sudo systemctl restart presto_ups.service
   ```

## Result
The script should now execute the `shutdown` command correctly, allowing the Raspberry Pi to power off cleanly on low battery.

