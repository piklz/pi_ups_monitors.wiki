<div align="center">
<p align="center">

[Running as a service continuously](https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units)

</p>
</div>
<p align="center"><img width="471" height="334" alt="image" src="https://github.com/user-attachments/assets/96d69ce0-898d-4af2-89b4-6a14440f9781" /></p>

<br></br>
<br></br>

### ♾️Here's an example cmd to Try setting the threshold warning to 40 : 


`sudo ~/pi_ups_monitors/scripts/presto_x728_monitor.py --install_as_service --low-battery-threshold 40 `


<br></br>
### pi on x728 hardware ⚡
### Here's an example cmd to Try setting the threshold warning to 40 + ntfy notifications send to phone (check how-to ntfy setup here) : 

`sudo ~/pi_ups_monitors/scripts/presto_x728_monitor.py --install_as_service --enable-ntfy  --ntfy-topic x728_YOUR_AWESOME_TOPIC --low-battery-threshold 40 `

you can change the options and resubmit as again via `--install_as_service` with the rest of flags to update the running service .

***

Now lets say your running the 
### pizero HAT-C hardware 
- lets install it as service to run continuously

Usually if you're running it continuously and you have a mobile ,you'll prob want notifications as well?!  so lets add the `--enable-ntfy` option too the command 👍 

`~/pi_ups_monitors/scripts/presto_hatc_monitor.py --install_as_service --enable-ntfy` 

this will now send you a notification thresholds are hit or if usb cable unplugged/plugged-in on default test topic `pizero_UPSc_TEST`

you can change this in future for your own warning messages eg pizero_hatc_OFFICE or pizero_hatc_GARDEN and subsequently add your new topics to your ntfy mobile app and subscribe to them 

***


### Defaults? :🛸


if you run it without anything set via flags/args the defaults will be as follows for both scripts :

`low-battery-threshold =  30`

`critical_threshold    = 10`

`NO notification enabled / topic is set as x728_UPS_TEST` |or| `pizero_UPSc_TEST `

`no install as service..`

- **_It will run as if its a live console script showing you current values and logging info journal_**


### The script checks the current battery voltage against both the `CRITICAL_THRESHOLD` and `LOW_THRESHOLD`.

## **Low Threshold**: 🔸🌡️
This is a warning state. When the voltage drops below this threshold, the script sends an alert notification (via Ntfy) to inform the user that the power is getting low and they should take action. This gives you a heads-up before the situation becomes dire. The script will continue to run and monitor the voltage.


***

## **Critical Threshold**: 🔻
This is the final, non-negotiable state that triggers a graceful shutdown. The critical threshold is always set to a voltage lower than the low threshold. When the battery voltage hits this point, the script initiates a system shutdown to prevent sudden power loss and potential data corruption.

***

**_TIP_** The reason for having both is to provide a tiered warning system. The low threshold gives you a chance to fix the issue (e.g., restore power to the Pi) before the automatic shutdown is triggered. It is a proactive alert, while the critical threshold is a last resort to protect the system.
<br></br>
In short, `LOW_THRESHOLD` is a notification, and `CRITICAL_THRESHOLD` is a command to shut down.