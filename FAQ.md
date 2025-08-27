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

The monitoring script is specifically designed to handle the different data outputs and power management protocols of each HAT.

### 3. What do the command flags do?

You can customize the script's behavior using the following command-line flags.

#### `--help`

This flag provides a quick summary of all available options and how to use them, which is perfect for new users or for a quick reference.

-   **Why use it?** It's a fundamental command-line utility that makes the script self-documenting. Instead of needing to look up documentation online, a user can simply run `./ups_monitor.py --help` to see all the available flags and a brief description of what they do.

#### `--ntfy [ntfy_topic]`

This flag enables the **Ntfy** notification feature. You must provide your unique **Ntfy topic** as the argument.

-   **Why use it?** This is a powerful feature for headless projects in remote locations. When a power issue occurs, you get an immediate push notification on your phone or desktop, allowing you to react quickly before your Raspberry Pi shuts down or loses power completely. Without this flag, the script will still perform a graceful shutdown but you won't be notified about the event.

*Example:* `./ups_monitor.py --hat geekworm --ntfy my_pi_alerts`

#### `--voltage [low_voltage_threshold]`

This flag lets you set a custom low-voltage threshold (in volts) at which the graceful shutdown is triggered. The script has a pre-configured safe default, but you may want to change it based on your specific battery or project needs.

-   **Why use it?** Some projects might have a different tolerance for low voltage, or you may want to shut down earlier to preserve more battery life. This flag gives you fine-grained control over the shutdown process.

*Example:* `./ups_monitor.py --hat waveshare --voltage 3.5`