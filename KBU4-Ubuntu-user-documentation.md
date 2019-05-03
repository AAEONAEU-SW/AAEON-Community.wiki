<h1><span id="How_to_install_your_operating_system" class="mw-headline">How to install your operating system</span></h1>
<h2><span id="Install_Ubuntu" class="mw-headline">Install Ubuntu</span></h2>
<p>Download the Ubuntu 16.04 ISO from the Ubuntu download page:</p>
<pre><a class="external free" href="https://www.ubuntu.com/download/desktop" rel="nofollow">https://www.ubuntu.com/download/desktop</a>
</pre>
<p>Burn the image on a USB stick. We suggest using Etcher for doing that. You can download it from</p>
<pre><a class="external free" href="https://etcher.io/" rel="nofollow">https://etcher.io</a>
</pre>
<p>Insert the USB installer disk in a empty USB port and proceed with a normal Ubuntu installation. After the system reboots, open a terminal and run:</p>
<pre>sudo apt update
sudo apt full-upgrade -y
sudo reboot
</pre>
<h2><span id="Install_AAEONC_kernel_from_PPA" class="mw-headline">Install AAEONC kernel from PPA</span></h2>
<p>After the reboot you need to add our repository and replace the default kernel:</p>
<pre>$ sudo add-apt-repository ppa:ubilinux/aaeonc
   PPA containing the kernel and support packages for aaeon community boards
   More info: <a class="external free" href="https://launchpad.net/~ubilinux/+archive/ubuntu/aaeonc" rel="nofollow">https://launchpad.net/~ubilinux/+archive/ubuntu/aaeonc</a>
   Press [ENTER] to continue or ctrl-c to cancel adding it
   gpg: keyring `/tmp/tmpeoxw49hz/secring.gpg' created
   gpg: keyring `/tmp/tmpeoxw49hz/pubring.gpg' created
   gpg: requesting key E952D27B from hkp server keyserver.ubuntu.com
   gpg: /tmp/tmpeoxw49hz/trustdb.gpg: trustdb created
   gpg: key E952D27B: public key "Launchpad PPA for ubilinux team" imported
   gpg: Total number processed: 1
   gpg:               imported: 1  (RSA: 1)
   OK
</pre>
<pre>$ sudo apt-get update
$ sudo apt-get --purge remove linux-*generic*
$ sudo apt-get install linux-image-generic-hwe-16.04-aaeonc
$ sudo apt-get --purge autoremove
$ sudo reboot
</pre>
<p>After the reboot you can verify that the kernel is indeed installed by typing:</p>
<pre>$ uname -srv
    Linux 4.10.0-42-generic #5000~aaeonc8-Ubuntu SMP Tue Jul 10 15:35:31 UTC 2018
</pre>
<h2><span id="Intel_graphics_stack" class="mw-headline">Intel graphics stack</span></h2>
<p>You can install Intel graphics firmware from:</p>
<pre>wget <a class="external free" href="https://download.01.org/gfx/ubuntu/16.04/main/pool/main/i/intel-graphics-update-tool/intel-graphics-update-tool_2.0.2_amd64.deb" rel="nofollow">https://download.01.org/gfx/ubuntu/16.04/main/pool/main/i/intel-graphics-update-tool/intel-graphics-update-tool_2.0.2_amd64.deb</a>
</pre>
<p>&nbsp;</p>
<p>Change directory to &ldquo;file path&rdquo;</p>
<pre>$ cd &lt;filepath&gt;/
</pre>
<p>install gdebi package manager:</p>
<pre>$ sudo apt-get install gdebi
</pre>
<p>Install the package with the following command: for Ubuntu* 16.04(64bits)</p>
<pre>$ sudo gdebi intel-graphics-update-tool_2.0.2_amd64.deb
</pre>
<p>Add PPA repository for stable mesa-utils</p>
<pre>$ sudo add-apt-repository ppa:paulo-miguel-dias/pkppa &amp;&amp; sudo apt-get update
</pre>
<p><br />Once installed, you can find the Intel&reg; Graphics Update Tool for Linux* OS in your application dashboard. Just look for the Intel&reg; logo, or begin typing &lsquo;Intel&rsquo;.</p>
<p>Or, if you are a power user, you can open a terminal and execute:</p>
<pre>$ intel-graphics-update-tool
</pre>
<p>Follow the instructions to install the driver and wait for the installation. After that, you must to reboot the board.</p>
<h2><span id="Brightness_Controller_for_Ubuntu" class="mw-headline">Brightness Controller for Ubuntu</span></h2>
<p>Install Brightness Controller with the following commands:</p>
<pre>$ sudo add-apt-repository ppa:apandada1/brightness-controller
</pre>
<pre>$ sudo apt-get update
</pre>
<pre>$ sudo apt-get install brightness-controller
</pre>
<p><br />After installation, search the &ldquo;<em>Brightness Controller</em>&rdquo; in your Ubuntu and control the brightness settings.</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<h1><span id="How_to_test_the_single_interfaces" class="mw-headline">How to test the single interfaces</span></h1>
<h2><span id="F75111_Digital_I.2FO" class="mw-headline">F75111 Digital I/O</span></h2>
<p>The DIO connector on the board is managed by a F75111 GPIO controller via i2c.</p>
<p>To enable it under ubuntu do:</p>
<ul>
<li>Remove the i2c_i801 module from blacklist</li>
</ul>
<pre>sudo sed -i 's/blacklist i2c_i801/# &amp;/' /etc/modprobe.d/blacklist.conf
</pre>
<ul>
<li>add the i2c_i801 modules to /etc/modules</li>
</ul>
<pre>echo -e "\n# Module for i2c gpio\ni2c_i801" | sudo tee -a /etc/modules &gt; /dev/null
</pre>
<ul>
<li>load the i2c device on startup</li>
</ul>
<pre>sudo sed -i '/exit 0/i echo "f75111 0x37" &gt; /sys/class/i2c-adapter/i2c-0/new_device' /etc/rc.local
</pre>
<ul>
<li>Restart the system</li>
</ul>
<pre>sudo reboot
</pre>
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
<p>Step 1. Install lm-sensors.</p>
<pre>&nbsp;&nbsp; &nbsp;$ sudo apt-get install lm-sensors</pre>
<p>&nbsp;&nbsp; &nbsp;<br />Step 2. Run sensors-detect and answer YES to &ldquo;Super I/O sensors&rdquo; questions.</p>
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
<p><br />&nbsp;&nbsp; &nbsp;<br />Step 4. Test the sensor output using the lm-sensors utility "sensors".</p>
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
<pre>$ sudo apt-get install i2c-tools
</pre>
<pre>$ sudo i2cdetect -l</pre>
<p>You should see one i2c device list like that:</p>
<pre> i2c-3	i2c       	i915 gmbus dpd                  	I2C adapter
 i2c-1	i2c       	i915 gmbus dpc                  	I2C adapter
 i2c-4	i2c       	DPDDC-A                         	I2C adapter
 i2c-2	i2c       	i915 gmbus dpb                  	I2C adapter
 i2c-0	smbus     	SMBus I801 adapter at f040      	SMBus adapter</pre>
<p>&nbsp;</p>
<h2><span id="Watchdog" class="mw-headline">Watchdog</span></h2>
<p>Enter as root user:</p>
<pre>$ sudo -i
</pre>
<p>Reboot after 1 minute:</p>
<pre>$ echo 1 &gt; /dev/watchdog</pre>