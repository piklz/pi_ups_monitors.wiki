<br> </br>
running :   <pre><code>cd ~/</code></pre> 
This takes to your home dir /homes/USERNAME/

- in your user home dir Enter & run:

<pre><code>git clone https://github.com/piklz/pi_ups_monitors/</code></pre>
- Enter the directory t osee the scripts:
<pre><code>cd ~/pi_ups_monitors/scripts</code></pre>

your main git dir path should look like this : /home/USERNAME/pi_ups_monitors/
but you dont need to be inside it to run the script as long as you use the tilde ~/ it will run from any location 

- run the script for your hat you're using, to see its usage and tips with options run this cmd :

x728<pre><code> ~/pi_ups_monitors/scripts/presto_x728_monitor.py --help</code></pre>

HAT-c<pre><code> ~/pi_ups_monitors/scripts/presto_hatc_monitor.py --help</code></pre>


- Test it live just run code without and args :
<pre><code>~/pi_ups_monitors/scripts/presto_x728_monitor.py</code></pre>
- to test your ntfy topic notification try cmd:
<pre><code>~/pi_ups_monitors/scripts/presto_x728_monitor.py --enable-ntfy --test-ntfy --ntfy-topic x728_TEST</code></pre>


<br> </br>

- heres the options you can use for [geekworm] **x728** :
<pre><code>usage: presto_x728_monitor.py [-h] [--install_as_service] [--uninstall] [--test-ntfy] [--enable-ntfy] [--ntfy-server NTFY_SERVER] [--ntfy-topic NTFY_TOPIC] [--low-battery-threshold LOW_BATTERY_THRESHOLD]
                              [--critical-low-threshold CRITICAL_LOW_THRESHOLD] [--debug]</code></pre>
                              
- heres the options you can use for [waveshare] **hat-c** :
<pre><code>usage: presto_hatc_monitor.py [-h] [--install_as_service] [--addr ADDR] [--ntfy-server NTFY_SERVER] [--ntfy-topic NTFY_TOPIC] [--power-threshold POWER_THRESHOLD] [--percent-threshold PERCENT_THRESHOLD]
                              [--battery-capacity BATTERY_CAPACITY] [--battery-voltage BATTERY_VOLTAGE] [--force-reinstall]</code></pre>

<br> </br>