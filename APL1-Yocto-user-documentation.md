<h1><span id="How_to_install_your_operating_system" class="mw-headline">How to install your operating system</span></h1>
<h2><span id="AAEON_Community_Yocto_BSP" class="mw-headline">AAEON Community Yocto BSP</span></h2>
<h3><span id="Supported_Yocto_Distribution" class="mw-headline">Supported Yocto Distribution</span></h3>
<table class="wikitable sortable jquery-tablesorter">
<thead>
<tr>
<th class="headerSort" tabindex="0" title="Sort ascending" role="columnheader button">Name</th>
<th class="headerSort" tabindex="0" title="Sort ascending" role="columnheader button">Version</th>
<th class="headerSort" tabindex="0" title="Sort ascending" role="columnheader button">Kernel</th>
<th class="headerSort" tabindex="0" title="Sort ascending" role="columnheader button">branch</th>
<th class="headerSort" tabindex="0" title="Sort ascending" role="columnheader button">url</th>
</tr>
</thead>
<tbody>
<tr>
<td>Pyro</td>
<td>2.3</td>
<td>linux-yocto v4.9<br />linux-yocto v4.10</td>
<td>pyro</td>
<td><a class="external free" href="https://github.com/emutex/aaeonc-yocto-bsp/tree/pyro" rel="nofollow">https://github.com/emutex/aaeonc-yocto-bsp/tree/pyro</a><br /><a class="external free" href="https://github.com/emutex/meta-aaeonc/tree/pyro" rel="nofollow">https://github.com/emutex/meta-aaeonc/tree/pyro</a></td>
</tr>
</tbody>
<tfoot></tfoot>
</table>
<h3><span id="Host_Setup" class="mw-headline">Host Setup</span></h3>
<p>to setup an host for building Yocto for AAEON Community set of boards follow the official yocto documentation here:</p>
<pre><a class="external free" href="https://www.yoctoproject.org/docs/latest/mega-manual/mega-manual.html#yp-resources" rel="nofollow">https://www.yoctoproject.org/docs/latest/mega-manual/mega-manual.html#yp-resources</a>
</pre>
<h3><span id="Obtain_Yocto_sources" class="mw-headline">Obtain Yocto sources</span></h3>
<p>To get the BSP you need to have repo installed and use it as:</p>
<ul>
<li>Install the repo utility:</li>
</ul>
<pre>mkdir ~/bin
curl <a class="external free" href="http://commondatastorage.googleapis.com/git-repo-downloads/repo" rel="nofollow">http://commondatastorage.googleapis.com/git-repo-downloads/repo</a> &gt; ~/bin/repo
chmod a+x ~/bin/repo
export PATH=$PATH:$HOME/bin
</pre>
<ul>
<li>Download the BSP source:</li>
</ul>
<pre>mkdir aaeonc-yocto-bsp
cd aaeonc-yocto-bsp
repo init -u <a class="external free" href="https://github.com/emutex/aaeonc-yocto-bsp.git" rel="nofollow">https://github.com/emutex/aaeonc-yocto-bsp.git</a> -b pyro
repo sync
</pre>
<p>At the end of the commands you have every metadata you need to start work with.</p>
<h3><span id="Build_an_Image" class="mw-headline">Build an Image</span></h3>
<p>To build a full image type from the source directory:</p>
<pre>TEMPLATECONF=meta-aaeonc/conf source oe-init-build-env
bitbake core-image-sato
</pre>
<p>&nbsp;</p>
<p>&nbsp;</p>
<h1><span id="How_to_test_the_single_interfaces" class="mw-headline">How to test the single interfaces</span></h1>
<h2><span id="Board_Specific_Instruction" class="mw-headline">Board Specific Instruction</span></h2>
<p>All the required modules for the AAEON Community series of board are integrated in the AAEON Community kernel from the ppa.</p>
<p>Not all the modules are loaded by default.</p>
<h4><span id="Hardware_monitor" class="mw-headline">Hardware monitor</span></h4>
<p>To read the value from the hardware sensors the lm-sensor package should be installed.</p>
<p>Run sensors-detect and answer YES to &ldquo;Super I/O sensors&rdquo;</p>
<pre>sensors-detect</pre>
<p>Test the sensor output using the lm-sensors utility "sensors".</p>
<pre>$ sensors

f71889fg-isa-0a10
Adapter: ISA adapter
+3.3V:        +3.22 V  
in1:          +0.72 V  (max =  +2.04 V)
in2:          +1.35 V  
in3:          +1.20 V  
in4:          +0.97 V  
in5:          +0.84 V  
in6:          +0.73 V  
3VSB:         +3.22 V  
Vbat:         +3.02 V  
fan1:           0 RPM  ALARM
fan2:           0 RPM  ALARM
fan3:           0 RPM  ALARM
temp1:        +40.0&deg;C  (high = +85.0&deg;C, hyst = +81.0&deg;C)
                       (crit = +100.0&deg;C, hyst = +96.0&deg;C)  sensor = transistor
temp2:        +38.0&deg;C  (high = +85.0&deg;C, hyst = +81.0&deg;C)
                       (crit = +100.0&deg;C, hyst = +96.0&deg;C)  sensor = transistor
temp3:          FAULT  (high = +70.0&deg;C, hyst = +68.0&deg;C)
                       (crit = +85.0&deg;C, hyst = +83.0&deg;C)  sensor = transistor
</pre>
<h4><span id="DIO" class="mw-headline">DIO</span></h4>
<p>The DIO connector on the board is managed by GPIO controller via i2c.</p>
<h5><span id="Usage_Example" class="mw-headline">Usage Example</span></h5>
<p>To set the DIO input 1 to 0 do:</p>
<pre>echo 0 &gt; /sys/class/gpio/export
echo out &gt; /sys/class/gpio/gpio0/direction
echo 1 &gt; /sys/class/gpio/gpio0/value
</pre>
<p>To read the DIO input 1:</p>
<pre>echo 0 &gt; /sys/class/gpio/export
echo in &gt; /sys/class/gpio/gpio0/direction
cat /sys/class/gpio/gpio0/value
</pre>
<h4><span id="F81801_Watchdog_Timer" class="mw-headline">F81801 Watchdog Timer</span></h4>
<p>Reboot after 1 minute:</p>
<pre>echo 1 &gt; /dev/watchdog</pre>