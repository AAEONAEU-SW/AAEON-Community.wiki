<h1><span id="Introduction" class="mw-headline">Introduction</span></h1>
<p>In the&nbsp;<a title="Accessing boards&rsquo; sensors: how to display Internal Temperature using Python" href="https://github.com/AAEONAEU-SW/AAEON-Community/wiki/Accessing-boards%E2%80%99-sensors%3A-how-to-display-Internal-Temperature-using-Python">previous tutorial</a>&nbsp;we followed the steps required to retrieve the temperature information provided by the on-board sensors, using the lm_sensors package. We extracted this information from the output of the sensors command and displayed the results on the terminal screen.</p>
<p>Taking the work done so far as a starting point, we will now show how the temperature information can be used to control external devices. A real-life situation in which this can be useful is the control of a cooling fan for the processor/board. The speed of the fan can be increased or decreased depending on the measured temperatures, or, if they are low enough, the fan can be stopped.</p>
<p>But for the purpose of demonstrating the interaction with external devices we will take a simpler approach and use the digital signals that we already discussed in previous posts to drive a set of LEDs. This will also give us the chance to see how the&nbsp;<strong>GPIO</strong>&nbsp;can be controlled from a&nbsp;<strong>Python script</strong>.</p>
<h2><span id="GPIO_Control_in_Python" class="mw-headline">GPIO Control in Python</span></h2>
<p>When we worked with the GPIO signals from the command line or in shell scripts we had to access different files in the&nbsp;<strong>/sys/class/gpio/</strong>&nbsp;directory hierarchy. In Python we have a library that encapsulates and hides these accesses and provides us with a very convenient programming interface. This library is&nbsp;<strong>python-periphery</strong>&nbsp;and we need to install it before making any additions to our Python code. But first we need to install pip, a Python package manager that is used to install python-periphery. So, these are the installation steps:</p>
<pre>&gt; sudo apt install python3-pip
&gt; sudo pip3 install python-periphery
</pre>
<p>Now we are ready to use the periphery module in our Python code.</p>
<h2><span id="Python_Script:_temp_control.py" class="mw-headline">Python Script: temp_control.py</span></h2>
<p>We will complete our new Python program by adding to our&nbsp;<a title="Accessing boards&rsquo; sensors: how to display Internal Temperature using Python" href="https://github.com/AAEONAEU-SW/AAEON-Community/wiki/Accessing-boards%E2%80%99-sensors%3A-how-to-display-Internal-Temperature-using-Python">previous script</a>&nbsp;<strong>the code that manages the GPIO.</strong></p>
<p>When we execute the sensor command on the PICO-APL3 board we get four temperature measurements. For the sake of simplicity we are using the maximum of these temperatures as our unique control input. For that reason we have modified the&nbsp;<strong>update_output()</strong>function to compute and display the maximum temperature.</p>
<p>The other modifications are additions needed to manage the GPIO and are highlighted in the following listing.</p>
<pre>#!/usr/bin/python3
</pre>
<pre>import subprocess
import re
import sys
import time
<strong>from periphery import GPIO</strong>
</pre>
<pre><strong>N_OUTPUTS = 4</strong>
<strong>gpio_outs = []</strong>
<strong>temp_thrs = [39.0, 46.0, 50.0, 53.0]</strong>
</pre>
<pre>def get_sensor_data():
   sensors_out = subprocess.run(['sensors'], stdout=subprocess.PIPE)
   return sensors_out.stdout.decode('utf-8')
</pre>
<pre>def parse_temps(sensor_data):
   temps = re.findall('\d+(?:\.\d+)?&deg;C ', sensor_data, re.MULTILINE)
   return [x[:-3] for x in temps]
</pre>
<pre>def update_output(temps):
   sys.stdout.write("Board:&nbsp;%s - Package:&nbsp;%s - Core 0:&nbsp;%s - Core 2:&nbsp;%s | MAX:&nbsp;%s\r"&nbsp;%
                    (temps[0], temps[1], temps[2], temps[3], max(temps)))
   sys.stdout.flush()
</pre>
<pre>def shutdown():
   <strong>cleanup_gpio()</strong>
   print()
   print("Goodbye!")
   print()
</pre>
<pre><strong> def init_gpio(n_outs):</strong>
   <strong>global gpio_outs</strong>
   <strong>gpio_outs = [GPIO(n, "low") for n in range(n_outs)]</strong>
</pre>
<pre><strong>def cleanup_gpio():</strong>
    <strong>for gpio in gpio_outs:</strong>
       <strong>gpio.write(False)</strong>
       <strong>gpio.direction = "in"</strong>
       <strong>gpio.close()</strong>
</pre>
<pre><strong>def drive_leds(values):</strong>
    <strong>temp = float(max(values))</strong>
    <strong>for k in range(len(gpio_outs)):</strong>
        <strong>gpio_outs[k].write(temp &gt; temp_thrs[k])</strong>
</pre>
<pre># Main program
<strong>init_gpio(N_OUTPUTS)</strong>
print()
print("System temperatures (&deg;C) reported by the 'sensors' command (Ctrl-C to stop):")
try:
    while True:
        data = get_sensor_data()
        temp_values = parse_temps(data)
        update_output(temp_values)
        <strong>drive_leds(temp_values)</strong>
        time.sleep(1)
except KeyboardInterrupt:
    shutdown()
</pre>
<p>At the beginning of the script the GPIO class is imported from the periphery module and some variables are defined:</p>
<ul>
<li><strong>N_OUTPUTS</strong>: The number of digital outputs used by the script.</li>
<li><strong>gpio_outs</strong>: a list of GPIO objects, which represent the four digital outputs.</li>
<li><strong>temp_thrs</strong>: a list of temperature thresholds.</li>
</ul>
<p>Additionally, we define the new functions:</p>
<ul>
<li><strong>init_gpio()</strong>: sets up the specified number of GPIOs as digital outputs and sets its value to LOW.</li>
<li><strong>cleanup_gpio()</strong>: changes all allocated outputs to inputs (for safety) and releases them.</li>
<li><strong>drive_leds()</strong>: computes the maximum temperature and compares it with the threshold values defined in temp_thrs: if the temperature is greater than one threshold, then the corresponding digital output is set HIGH, otherwise it is set LOW. For example, for the values shown in the listing above, for a temperature of 52&deg;C the first three outputs will be activated, but not the fourth (the fourth threshold is 53&deg;C).</li>
</ul>
<p>The&nbsp;<strong>drive_leds()</strong>&nbsp;function is called on every iteration of the main loop, so the digital outputs will be updated periodically following the variations of the maximum temperature.</p>
<p>&nbsp;</p>
<h2><span id="Demo_Circuit" class="mw-headline">Demo Circuit</span></h2>
<p><a class="image" href="https://wiki.aaeon-community.com/index.php?title=File:Democircuittemperature.png"><img src="https://wiki.aaeon-community.com/images/thumb/a/a0/Democircuittemperature.png/800px-Democircuittemperature.png" srcset="/images/thumb/a/a0/Democircuittemperature.png/1200px-Democircuittemperature.png 1.5x, /images/a/a0/Democircuittemperature.png 2x" alt="Democircuittemperature.png" width="800" height="464" /></a></p>
<p>We have used a digital inverter IC (74HC04) to provide buffering for the GPIO signals. The main reasons is that this type of device is very easy to get, has a wide power supply range that allows to use the 3.3V available in the CN60 header, their outputs can drive the currents required by an LED and, finally, this way the wiring is greatly simplified.</p>
<p>We connect the GPIO signals (digital outputs) to the inverters&rsquo; inputs, and drive the LEDs with the outputs. The 74HC04 includes 6 inverters as shown in the following diagram:</p>
<p><a class="image" href="https://wiki.aaeon-community.com/index.php?title=File:Diagram.jpg"><img src="https://wiki.aaeon-community.com/images/5/52/Diagram.jpg" alt="Diagram.jpg" width="600" height="357" /></a></p>
<p>We are only using four or them (1-4), so we connect the inputs of the remaining inverters 5 and 6 to Vcc (could be also GND, they just need to be tied to a constant logic level) to avoid unwanted switching and oscillations.</p>
<p>Every LED is controlled by one of the GPIOs. So as the temperature increases the LEDs will turn on in order, controlled by the&nbsp;<strong>drive_leds()</strong>&nbsp;function:</p>
<table class="wikitable">
<tbody>
<tr>
<th>Temperature</th>
<th>L0</th>
<th>L1</th>
<th>L2</th>
<th>L3</th>
</tr>
<tr>
<td>T &lt;= 39&deg;C</td>
<td>off</td>
<td>off</td>
<td>off</td>
<td>off</td>
</tr>
<tr>
<td>39&deg;C &lt; T &lt;= 46&deg;C</td>
<td>on</td>
<td>off</td>
<td>off</td>
<td>off</td>
</tr>
<tr>
<td>46&deg;C &lt; T &lt;= 50&deg;C</td>
<td>on</td>
<td>on</td>
<td>off</td>
<td>off</td>
</tr>
<tr>
<td>50&deg;C &lt; T &lt;= 53&deg;C</td>
<td>on</td>
<td>on</td>
<td>on</td>
<td>off</td>
</tr>
<tr>
<td>T &gt; 53&deg;C</td>
<td>on</td>
<td>on</td>
<td>on</td>
<td>on</td>
</tr>
</tbody>
</table>
<h2><span id="Testing_the_Script" class="mw-headline">Testing the Script</span></h2>
<p>In this case the script requires root permissions because of the access to the GPIO signals:</p>
<pre>apl3@APL3:~$ sudo python3 temp_control.py 
</pre>
<pre>System temperatures (&deg;C) reported by the 'sensors' command (Ctrl-C to stop):
Board: 35.0 - Package: 39.0 - Core 0: 41.0 - Core 2: 39.0 | MAX: 41.0
</pre>
<p>The control of the LEDs can be checked by temporarily increasing the processor load and thereby the temperature:</p>
<pre>&gt; stress -c 16 -t 30s -q &amp; python3 temp_display.py
</pre>
<p>The&nbsp;<strong>stress</strong>&nbsp;command will cause a temperature increase enough to turn on the four LEDs. After 30 seconds the load will return to a normal level and the &lsquo;higher&rsquo; LEDs will turn off; only L0 (and maybe, sporadically, L1) will remain on.</p>