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
<p>to setup an host for building Yocto for AAEON Community set of boards:</p>
<pre>    $ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib \
    build-essential chrpath socat cpio python python3 python3-pip python3-pexpect \
    xz-utils debianutils iputils-ping libsdl1.2-dev xterm
</pre>
<p>&nbsp;</p>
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
<li>Create your workspace directory:</li>
</ul>
<pre>mkdir aaeonc-yocto-bsp
cd aaeonc-yocto-bsp
</pre>
<ul>
<li>&nbsp; &nbsp;Download the latest Pyro release and enter the poky directory:</li>
</ul>
<pre> git clone -b pyro git://git.yoctoproject.org/poky.git
 cd poky

</pre>
<ul>
<li>Download the latest Intel BSP layer version for Pyro:</li>
</ul>
<pre> git clone -b pyro git://git.yoctoproject.org/meta-intel.git
</pre>
<ul>
<li>Download the latest collection of layers for OE-core universe for Pyro:</li>
</ul>
<pre> git clone -b pyro git://git.openembedded.org/meta-openembedded
</pre>
<ul>
<li>Download this AAEON Community BSP layer for Pyro:</li>
</ul>
<pre> git clone -b pyro https://github.com/emutex/meta-aaeonc
</pre>
<h3><span id="Build_an_Image" class="mw-headline">Build an Image</span></h3>
<p>To build a full image type from the source directory:</p>
<pre>TEMPLATECONF=meta-aaeonc/conf source oe-init-build-env
bitbake core-image-sato
</pre>
<h1><span id="How_to_test_the_single_interfaces" class="mw-headline">How to test the single interfaces</span></h1>
<h2><span id="Board_Specific_Instruction" class="mw-headline">Board Specific Instruction</span></h2>
<p>All the required modules for the AAEON Community series of board are integrated in the AAEON Community kernel from the ppa.</p>
<p>Not all the modules are loaded by default.</p>
<h2><span id="F75111_Digital_I.2FO" class="mw-headline">F75111 Digital I/O</span></h2>
<p>The DIO connector on the board is managed by a F75111 GPIO controller via i2c.</p>
<h4><span id="Usage_Example" class="mw-headline">Usage Example</span></h4>
<p>Enter as sudo user:</p>
<pre>sudo su
</pre>
<p>To set the DIO input 0 to 1 do:</p>
<pre>echo 504 &gt; /sys/class/gpio/export
echo out &gt; /sys/class/gpio/gpio504/direction
echo 1 &gt; /sys/class/gpio/gpio504/value
cat /sys/class/gpio/gpio504/value
</pre>
<p>To read the DIO input 1:</p>
<pre>echo 505 &gt; /sys/class/gpio/export
echo in &gt; /sys/class/gpio/gpio505/direction
cat /sys/class/gpio/gpio505/value
</pre>
<p>The chip has 4 gpio output from 504 to 507 that can be used.</p>
<h2><span id="Hardware_monitoring_sensors" class="mw-headline">Hardware monitoring sensors</span></h2>
<p>Use lm-sensors to access:</p>
<p>&nbsp;&nbsp; &nbsp;<br />Step 1. Run sensors-detect and answer YES to &ldquo;Super I/O sensors&rdquo; questions.</p>
<pre>&nbsp;&nbsp; &nbsp;$ sudo sensors-detect

Do you want to scan for Super I/O sensors? (YES/no): yes
Probing for Super-I/O at 0x2e/0x2f
Trying family `National Semiconductor/ITE'...               No
Trying family `SMSC'...                                     No
Trying family `VIA/Winbond/Nuvoton/Fintek'...               Yes
Found `Fintek F71889FG/F81801U Super IO Sensors'            Success!
    (address 0xa10, driver `f71882fg')
Probing for Super-I/O at 0x4e/0x4f
Trying family `National Semiconductor/ITE'...               No
Trying family `SMSC'...                                     No
Trying family `VIA/Winbond/Nuvoton/Fintek'...               No
Trying family `ITE'...                                      No

</pre>
<p><br />&nbsp;&nbsp; &nbsp;<br />Step 2. Test the sensor output using the lm-sensors utility "sensors".</p>
<pre>&nbsp;&nbsp; &nbsp;$ sensors</pre>
<p>You should see one sensor output like:</p>
<pre>pch_skylake-virtual-0
Adapter: Virtual device
temp1:        +61.0&deg;C  

acpitz-virtual-0
Adapter: Virtual device
temp1:        +27.8&deg;C  (crit = +119.0&deg;C)
temp2:        +29.8&deg;C  (crit = +119.0&deg;C)

coretemp-isa-0000
Adapter: ISA adapter
Package id 0:  +60.0&deg;C  (high = +100.0&deg;C, crit = +100.0&deg;C)
Core 0:        +58.0&deg;C  (high = +100.0&deg;C, crit = +100.0&deg;C)
Core 1:        +60.0&deg;C  (high = +100.0&deg;C, crit = +100.0&deg;C)

f81801u-isa-0a10
Adapter: ISA adapter
in0:          +1.70 V  
in1:          +0.57 V  (max =  +2.04 V)
in2:          +1.19 V  
in3:          +1.02 V  
in4:          +0.72 V  
in5:          +0.53 V  
in6:          +0.38 V  
in7:          +1.71 V  
in8:          +1.62 V  
fan1:        1338 RPM
fan2:           0 RPM  ALARM
fan3:           0 RPM  ALARM
temp1:        +56.0&deg;C  (high = +85.0&deg;C, hyst = +81.0&deg;C)
                       (crit = +100.0&deg;C, hyst = +96.0&deg;C)  sensor = transistor
temp2:        +44.0&deg;C  (high = +85.0&deg;C, hyst = +81.0&deg;C)
                       (crit = +100.0&deg;C, hyst = +96.0&deg;C)  sensor = transistor
temp3:          FAULT  (high = +70.0&deg;C, hyst = +68.0&deg;C)
                       (crit = +85.0&deg;C, hyst = +83.0&deg;C)  sensor = transistor
</pre>
<p>&nbsp;</p>
<h2><span id="I2C" class="mw-headline">I2C</span></h2>
<p>You can use i2c-tools to access i2c bus on EC.</p>
<pre>$ sudo i2cdetect -l</pre>
<p>You should see one i2c device list like that:</p>
<pre> i2c-3	i2c       	i915 gmbus dpd                  	I2C adapter
 i2c-1	i2c       	i915 gmbus dpc                  	I2C adapter
 i2c-4	i2c       	DPDDC-A                         	I2C adapter
 i2c-2	i2c       	i915 gmbus dpb                  	I2C adapter
 i2c-0	smbus     	SMBus I801 adapter at f040      	SMBus adapter</pre>
<p>&nbsp;</p>
<h2><span id="Watchdog" class="mw-headline">Watchdog</span></h2>
<p>Reboot after 1 minute:</p>
<pre>$ echo 1 &gt; /dev/watchdog</pre>