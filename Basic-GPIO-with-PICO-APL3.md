<h2><span id="Basic_GPIO_Control_from_a_Shell_Script" class="mw-headline">Basic GPIO Control from a Shell Script</span></h2>
<p>The AAEON PICO-APL3 board features 4 GPIO pins that are available for the user. These signals are accessible on the 6-pin header CN60:</p>
<p><a class="image" href="https://wiki.aaeon-community.com/index.php?title=File:Pic01.jpg"><img src="https://wiki.aaeon-community.com/images/0/04/Pic01.jpg" alt="Pic01.jpg" width="533" height="402" /></a></p>
<p>The pins in the header are mapped as shown in the following table:</p>
<table class="wikitable">
<tbody>
<tr>
<td>GPIO_2</td>
<td>GPIO_3</td>
<td>GND</td>
</tr>
<tr>
<td>VCC</td>
<td>GPIO_0</td>
<td>GPIO_1</td>
</tr>
</tbody>
</table>
<p><br />There are different ways in which these pins can be controlled from a user application (e.g. in Python) but the goal of this tutorial is to describe the steps required to perform this control in a very simple way from a Linux terminal using the command line, or maybe a shell script. The proposed method uses the sysfs interface to control the digital signals. The signals are mapped to the directory</p>
<pre>/sys/class/gpio
</pre>
<p>The user can control these signals by reading or writing different virtual files that are present in this directory. It should be noted that these operations require root access.</p>
<h3><span id="GPIO_Setup" class="mw-headline">GPIO Setup</span></h3>
<p>In order to make available the GPIO signals the first thing to do is to &lsquo;export&rsquo; the desired signal numbers. This means writing the signal number to the&nbsp;<strong>/sys/class/gpio/export</strong>&nbsp;file. For example, if we want to use GPIO3:</p>
<pre># echo 3 &gt; /sys/class/gpio/export
</pre>
<p>After running this command a new directory will show up, /sys/class/gpio/gpio3. The next step is to establish the type of digital signal the we want, input or output. This setup is achieved by writing to the /sys/class/gpio/gpioNN/direction file (where NN is the signal number). In our case, for GPIO3:</p>
<pre>&bull;	Input:		# echo &ldquo;in&rdquo; &gt; /sys/class/gpio/gpio3/direction
&bull;	Output:		# echo &ldquo;out&rdquo; &gt; /sys/class/gpio/gpio3/direction
</pre>
<h3><span id="Input_and_Output_Operations" class="mw-headline">Input and Output Operations</span></h3>
<p>Once the GPIO signal is setup the interaction with the physical signals boil down to accessing the file&nbsp;<strong>/sys/class/gpio/gpioNN/value</strong>. Depending on the type of signal we need to read from this file or write to it. Continuing with the GPIO3 example:</p>
<pre>&bull;	Read input:	# cat /sys/class/gpio/gpio3/value
 		# 1 (or &lsquo;0&rsquo;, depending on the logical value present at GPIO3)
&bull;	Write output:	# echo 1 &gt; /sys/class/gpio/gpio3/value (to set GPIO3 high)
		# echo 0 &gt; /sys/class/gpio/gpio3/value (to set GPIO3 low)
</pre>
<h3><span id="GPIO_Release" class="mw-headline">GPIO Release</span></h3>
<p>When the use of the GPIO signals is no longer necessary, it is good practice to release them. For GPIO3 the command is:</p>
<pre># echo 3 &gt; /sys/class/gpio/unexport
</pre>
<h3><span id="Example_Script:_blink.sh" class="mw-headline">Example Script: blink.sh</span></h3>
<p>As a way of illustrating the concepts exposed so far, a shell script is provided that configures one of the GPIO signals as output and toggles its value with a 1-second period (0.3s ON, 0.7s OFF), until the user presses Ctrl-C. Please remember that this script must be executed as root. Also, the GPIO used must be passed as a parameter when the script is called. For example, to toggle GPIO2 the script should be called as follows:</p>
<pre># ./blink 2
</pre>
<p>&emsp;</p>
<pre>#!/bin/bash
# blink.sh &ndash; Turn GPIO on and off indefinitely.

GPIO_PATH=/sys/class/gpio
ON="1"
OFF="0"
PIN=$1
OUT="out"

exportPin()
{
	if [&nbsp;! -e $GPIO_PATH/gpio$1 ]; then
		echo "$1" &gt; $GPIO_PATH/export
	fi
}

unexportPin()
{
	if [ -e $GPIO_PATH/gpio$1 ]; then
		echo "$1" &gt; $GPIO_PATH/unexport
	fi
}

setDirection()
{
	echo $2 &gt; $GPIO_PATH/gpio$1/direction
}

setOutState()
{
	echo $2 &gt; $GPIO_PATH/gpio$1/value
}

shutDown()
{
	setOutState $PIN $OFF
	unexportPin $PIN
	echo
	echo "Shutting down $0..."
	exit 0
}

trap shutDown SIGINT

# Setup output pin
exportPin $PIN
setDirection $PIN $OUT
setOutState $PIN $OFF

# Loop until the user hits Ctrl-C
while [ 1 ]
do
	# Turn on LED
	setOutState $PIN $ON
	# Pause
	sleep 0.3
	# Turn off LED
	setOutState $PIN $OFF
	# Pause
	sleep 0.7
done
</pre>
<p>&nbsp;</p>
<h3><span id="Demo_Circuit" class="mw-headline">Demo Circuit</span></h3>
<p>The real utility of the GPIO signals is to allow the PICO board to interact with external devices. Some very simple examples that come to mind are push-buttons (digital inputs) and light indicators (digital outputs). The circuit presented here allows to use the output managed by the script blink.sh to switch on and off an LED. Due to the limitations of the GPIO pins in the PICO board, we cannot connect an LED directly to a GPIO output: the current supplied by the GPIO is not enough to drive an LED properly. For this reason a transistor is used as current amplifier (a general purpose NPN bipolar transistor is well suited, e.g. 2N3904). The 3.3V power present in connector CN60 is used to supply the circuit. The following picture shows how to wire the circuit to GPIO header on the PICO board:</p>
<p><a class="image" href="https://wiki.aaeon-community.com/index.php?title=File:Pic2.jpg"><img src="https://wiki.aaeon-community.com/images/3/37/Pic2.jpg" alt="Pic2.jpg" width="1380" height="762" /></a></p>
<p>The GPIO0 used in this case is GPIO0 (green wire), so the script should be run as follows:</p>
<pre># ./blink 0</pre>