<div id="toc" class="toc">
<div class="toctitle">
<h2>Contents</h2>
<span class="toctoggle">&nbsp;[<a class="togglelink" tabindex="0" role="button">hide</a>]&nbsp;</span></div>
<ul>
<li class="toclevel-1 tocsection-1"><a href="https://wiki.aaeon-community.com/index.php?title=APL1_Ubuntu_user_documentation#How_to_install_your_operating_system"><span class="tocnumber">1</span><span class="toctext">How to install your operating system</span></a>
<ul>
<li class="toclevel-2 tocsection-2"><a href="https://wiki.aaeon-community.com/index.php?title=APL1_Ubuntu_user_documentation#Install_Ubuntu"><span class="tocnumber">1.1</span><span class="toctext">Install Ubuntu</span></a></li>
<li class="toclevel-2 tocsection-3"><a href="https://wiki.aaeon-community.com/index.php?title=APL1_Ubuntu_user_documentation#Install_AAEONC_kernel_from_PPA"><span class="tocnumber">1.2</span><span class="toctext">Install AAEONC kernel from PPA</span></a></li>
<li class="toclevel-2 tocsection-4"><a href="https://wiki.aaeon-community.com/index.php?title=APL1_Ubuntu_user_documentation#Intel_graphics_stack"><span class="tocnumber">1.3</span><span class="toctext">Intel graphics stack</span></a></li>
<li class="toclevel-2 tocsection-5"><a href="https://wiki.aaeon-community.com/index.php?title=APL1_Ubuntu_user_documentation#Brightness_Controller_for_Ubuntu"><span class="tocnumber">1.4</span><span class="toctext">Brightness Controller for Ubuntu</span></a></li>
</ul>
</li>
<li class="toclevel-1 tocsection-6"><a href="https://wiki.aaeon-community.com/index.php?title=APL1_Ubuntu_user_documentation#How_to_test_the_single_interfaces"><span class="tocnumber">2</span><span class="toctext">How to test the single interfaces</span></a>
<ul>
<li class="toclevel-2 tocsection-7"><a href="https://wiki.aaeon-community.com/index.php?title=APL1_Ubuntu_user_documentation#GPIO"><span class="tocnumber">2.1</span><span class="toctext">GPIO</span></a></li>
<li class="toclevel-2 tocsection-8"><a href="https://wiki.aaeon-community.com/index.php?title=APL1_Ubuntu_user_documentation#Hardware_monitoring_sensors"><span class="tocnumber">2.2</span><span class="toctext">Hardware monitoring sensors</span></a></li>
<li class="toclevel-2 tocsection-9"><a href="https://wiki.aaeon-community.com/index.php?title=APL1_Ubuntu_user_documentation#I2C"><span class="tocnumber">2.3</span><span class="toctext">I2C</span></a></li>
<li class="toclevel-2 tocsection-10"><a href="https://wiki.aaeon-community.com/index.php?title=APL1_Ubuntu_user_documentation#Watchdog"><span class="tocnumber">2.4</span><span class="toctext">Watchdog</span></a></li>
<li class="toclevel-2 tocsection-11"><a href="https://wiki.aaeon-community.com/index.php?title=APL1_Ubuntu_user_documentation#TPM"><span class="tocnumber">2.5</span><span class="toctext">TPM</span></a></li>
</ul>
</li>
</ul>
</div>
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
</pre>
<p>The output will be:</p>
<pre>   PPA containing the kernel and support packages for aaeon community boards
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
<p>After that, type the following commands to remove the generic kernel and install the specific one for the PICO-APL1 board</p>
<pre>$ sudo apt-get update
$ sudo apt-get --purge remove linux-*generic*
$ sudo apt-get install linux-image-generic-hwe-16.04-aaeonc
$ sudo apt-get --purge autoremove
$ sudo reboot
</pre>
<p>After the reboot you can verify that the kernel is indeed installed by typing:</p>
<pre>$ uname -srv
    Linux 4.10.0-42-generic #5000~aaeonc6-Ubuntu SMP Thu Jan 11 12:27:30 UTC 2018
</pre>
<h2><span id="Intel_graphics_stack" class="mw-headline">Intel graphics stack</span></h2>
<p>You can install Intel graphics firmware from:</p>
<pre><a class="external free" href="https://download.01.org/gfx/ubuntu/16.04/main/pool/main/i/intel-graphics-update-tool" rel="nofollow">https://download.01.org/gfx/ubuntu/16.04/main/pool/main/i/intel-graphics-update-tool</a>
</pre>
<p>Select the .deb package to download:</p>
<pre> intel-graphics-update-tool_2.0.2_amd64.deb
</pre>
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
<h2><span id="GPIO" class="mw-headline">GPIO</span></h2>
<p>All the GPIO interfaces are based in&nbsp;<code>/sys/class/gpio/</code>.</p>
<p>You first have to request a GPIO. So if we wanted to request&nbsp;GPIO 0, we would do:</p>
<pre>root:/&gt; echo 0 &gt; /sys/class/gpio/export
</pre>
<p>If this process was successful, you would end up with a /sys/class/gpio/gpio0 directory.</p>
<p>Then when we were done with it, we would release it by doing:</p>
<pre>root:/&gt; echo 0 &gt; /sys/class/gpio/unexport
</pre>
<p>To set&nbsp;GPIO&nbsp;0 to an input:</p>
<pre>root:/&gt; echo in &gt; /sys/class/gpio/gpio0/direction
</pre>
<p>To set&nbsp;GPIO&nbsp;0 to a high output:</p>
<pre>root:/&gt; echo high &gt; /sys/class/gpio/gpio0/direction
</pre>
<p>To set GPIO&nbsp;0's value to 0:</p>
<pre>root:/&gt; echo 0 &gt; /sys/class/gpio/gpio23/value
</pre>
<p>To read GPIO 0's current value:</p>
<pre>root:/&gt; cat /sys/class/gpio/gpio23/value
0
</pre>
<h2><span id="Hardware_monitoring_sensors" class="mw-headline">Hardware monitoring sensors</span></h2>
<p>Use lm-sensors to access:</p>
<p>Step 1. Install lm-sensors.</p>
<pre>&nbsp;&nbsp; &nbsp;$ sudo apt-get install lm-sensors</pre>
<p>&nbsp;&nbsp; &nbsp;<br />Step 2. Run sensors-detect and answer YES to &ldquo;Super I/O sensors&rdquo; questions.</p>
<pre>&nbsp;&nbsp; &nbsp;$ sudo sensors-detect</pre>
<p>&nbsp;&nbsp; &nbsp;<br />Step 4. Test the sensor output using the lm-sensors utility "sensors".</p>
<pre>&nbsp;&nbsp; &nbsp;$ sensors</pre>
<p>You should see one sensor output like:</p>
<pre>aaeonec-isa-0000
Adapter: ISA adapter
in0:          +0.89 V  
in1:          +2.97 V  
in2:          +1.35 V  
in3:          +2.97 V  
in4:          +2.97 V  
in5:          +2.97 V  
fan1:           0 RPM
temp1:        +36.0&deg;C  
coretemp-isa-0000
Adapter: ISA adapter
Package id 0:  +40.0&deg;C  (high = +105.0&deg;C, crit = +105.0&deg;C)
Core 0:        +40.0&deg;C  (high = +105.0&deg;C, crit = +105.0&deg;C)
Core 1:        +40.0&deg;C  (high = +105.0&deg;C, crit = +105.0&deg;C)
Core 2:        +38.0&deg;C  (high = +105.0&deg;C, crit = +105.0&deg;C)
Core 3:        +38.0&deg;C  (high = +105.0&deg;C, crit = +105.0&deg;C)
</pre>
<p><br />&nbsp;</p>
<h2><span id="I2C" class="mw-headline">I2C</span></h2>
<p>You can use i2c-tools to access i2c bus on EC.</p>
<pre>$ sudo apt-get install i2c-tools
</pre>
<pre>$ sudo i2cdetect -l</pre>
<p>You should see one i2c device list like that:</p>
<pre>i2c-3	i2c       	i915 gmbus misc                 	I2C adapter
i2c-1	i2c       	i915 gmbus dpb                  	I2C adapter
i2c-6	i2c       	Synopsys DesignWare I2C adapter 	I2C adapter
i2c-4	i2c       	Synopsys DesignWare I2C adapter 	I2C adapter
i2c-2	i2c       	i915 gmbus dpc                  	I2C adapter
i2c-0	smbus     	EC I2C Host Controller 1        	SMBus adapter
i2c-5	i2c       	Synopsys DesignWare I2C adapter 	I2C adapter
</pre>
<p>If you can't see the above output, be sure to have the i2c-dev kernel module loaded with</p>
<pre>sudo modprobe i2c-dev
</pre>
<p>And then try again to list the i2c devices with</p>
<pre>sudo i2cdetect -l

</pre>
<p>&nbsp;</p>
<h2><span id="Watchdog" class="mw-headline">Watchdog</span></h2>
<p>Enter as root user:</p>
<pre>$ sudo -i
</pre>
<p>Reboot after 1 minute:</p>
<pre>$ echo 1 &gt; /dev/watchdog</pre>
<h2><span id="TPM" class="mw-headline">TPM</span></h2>
<p>Download from:</p>
<pre><a class="external free" href="https://github.com/Infineon/eltt2" rel="nofollow">https://github.com/Infineon/eltt2</a>
</pre>
<p>Build the eltt2 tool and run:</p>
<pre>make
</pre>
<pre>./eltt2 -g
</pre>
<pre>TPM capability information:
==============================&lt;wbr&gt;&lt;/wbr&gt;===========================
TPM_PT_FAMILY_INDICATOR:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;wbr&gt;&lt;/wbr&gt;&nbsp; 2.0\00
TPM_PT_LEVEL:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;wbr&gt;&lt;/wbr&gt;&nbsp; 0
TPM_PT_REVISION:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;wbr&gt;&lt;/wbr&gt;&nbsp; 116
TPM_PT_DAY_OF_YEAR:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;wbr&gt;&lt;/wbr&gt;&nbsp; 209
TPM_PT_YEAR:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;wbr&gt;&lt;/wbr&gt;&nbsp; 2015
TPM_PT_MANUFACTURER:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;wbr&gt;&lt;/wbr&gt;&nbsp; IFX\00
TPM_PT_VENDOR_STRING:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;wbr&gt;&lt;/wbr&gt;&nbsp; SLB9665\00\00\00\00\00\00\00\&lt;wbr&gt;&lt;/wbr&gt;00\00
TPM_PT_VENDOR_TPM_TYPE:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;wbr&gt;&lt;/wbr&gt;&nbsp; 0
TPM_PT_FIRMWARE_VERSION:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;wbr&gt;&lt;/wbr&gt;&nbsp; 5.51.2098.0

TPM_PT_MEMORY:
==============================&lt;wbr&gt;&lt;/wbr&gt;===========================
Shared RAM:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 0 CLEAR
Shared NV:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1 SET
Object Copied To Ram:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1 SET

TPM_PT_PERMANENT:
==============================&lt;wbr&gt;&lt;/wbr&gt;===========================
Owner Auth Set:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 0 CLEAR
Sendorsement Auth Set:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 0 CLEAR
Lockout Auth Set:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 0 CLEAR
Disable Clear:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1 SET
In Lockout:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1 SET
TPM Generated EPS:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 0 CLEAR

TPM_PT_STARTUP_CLEAR:
==============================&lt;wbr&gt;&lt;/wbr&gt;===========================
Ph Enable:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 0 CLEAR
Sh Enable:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 0 CLEAR
Eh Enable:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1 SET
Orderly:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;wbr&gt;&lt;/wbr&gt;&nbsp; 0 CLEAR</pre>