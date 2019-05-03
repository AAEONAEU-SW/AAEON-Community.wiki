<h2><span id="What_is_digital_signage.3F" class="mw-headline"><strong>What is digital signage?</strong></span></h2>
<p>Digital signage is an effective way to promote your business. Nowadays you can see it in cinemas, restaurants, public spaces, institutional places, public transport, and so on. Digital signage can be used to display many, different advertise on a single screen, increasing the chances to capture people&rsquo;s attention on them. One of the most common usage of digital signage is to advertise products or services, marketing in a word! Usually, digital signage is implemented using a mediaplayer software running on a &ldquo;mini-pc&rdquo; which is connected to a large flat display and that loops reliably the contents we need to promote.</p>
<p><br />In this tutorial you will learn how to assemble your digital signage system using a PICO-APL4 board, a digital signage software (Rise Vision) and a generic display.</p>
<table class="wikitable">
<tbody>
<tr>
<th colspan="2">REQUIREMENTS</th>
</tr>
<tr>
<td>Hardware Platform</td>
<td><a class="external text" href="https://github.com/AAEONAEU-SW/AAEON-Community/wiki/APL4-Specifications" rel="nofollow">AAEON Pico-APL4</a></td>
</tr>
<tr>
<td>Display</td>
<td>Generic HDMI monitor / HDMI TV</td>
</tr>
<tr>
<td>Operating System</td>
<td><a class="external text" href="https://github.com/AAEONAEU-SW/AAEON-Community/wiki/APL4-Ubuntu-user-documentation" rel="nofollow">Ubuntu 16.04.3</a></td>
</tr>
<tr>
<td>Connection</td>
<td>HDMI cable, USB keyboard/mouse, Internet Connection</td>
</tr>
<tr>
<td>Software</td>
<td><a class="external text" href="https://www.risevision.com/" rel="nofollow">Rise Vision</a></td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<h2><span id="How_to_set_up_the_system." class="mw-headline">How to set up the system.</span></h2>
<p>Connect your PICO-APL4 board to a display or TV using a HDMI cable. For the Initial set up, you will also need a keyboard and a mouse to interact with to the OS and install the required software.</p>
<p><a class="image" href="https://wiki.aaeon-community.com/index.php?title=File:DigitalSignage1.jpg"><img src="https://wiki.aaeon-community.com/images/thumb/2/22/DigitalSignage1.jpg/350px-DigitalSignage1.jpg" srcset="/images/thumb/2/22/DigitalSignage1.jpg/525px-DigitalSignage1.jpg 1.5x, /images/thumb/2/22/DigitalSignage1.jpg/700px-DigitalSignage1.jpg 2x" alt="DigitalSignage1.jpg" width="350" height="350" /></a></p>
<h2><span id="How_to_install_Ubuntu_16.04_on_the_PICO-APL4_board" class="mw-headline">How to install Ubuntu 16.04 on the PICO-APL4 board</span></h2>
<p>For this demo, we recommend installing Ubuntu 16.04.3 on your APL4 board. You will find all the necessary instructions about the OS installation here:</p>
<p><a class="external free" href="https://wiki.aaeon-community.com/index.php?title=APL4_Ubuntu_user_documentation#How_to_install_your_operating_system" rel="nofollow">https://wiki.aaeon-community.com/index.php?title=APL4_Ubuntu_user_documentation#How_to_install_your_operating_system</a></p>
<p>Now that you have your basic system set up, let&rsquo;s move on to creating the content!</p>
<p>&nbsp;</p>
<h2><span id="How_to_create_a_simple_presentation_using_Rise_Vision" class="mw-headline">How to create a simple presentation using Rise Vision</span></h2>
<p>Rise Vision is a software for digital signage that can help you to set up a digital-signage system and to create and play one or more presentations on your screen. A Presentation is what will be looped on your monitor and it is typically made up of text, images, and videos. A Presentation can be used to promote your business, a product, an event and so on. Rise Vision offers many Presentation Templates ready to be used or you can create your own Presentation from scratch using a blank Presentation. For the purposes of getting started let&rsquo;s begin with the very simple Full Screen Image Template.</p>
<p>&nbsp;</p>
<h3><span id="Register_for_a_free_account_on_Rise_Vision:" class="mw-headline">Register for a free account on Rise Vision:</span></h3>
<p>First you need to register on Rise Vision. To do so, go to&nbsp;<a class="external free" href="https://apps.risevision.com/createaccount/" rel="nofollow">https://apps.risevision.com/createaccount/</a>&nbsp;and follow the instruction on the website. At the end of the registration, you will receive a confirmation email, if not, check in your spam folder or repeat the process.</p>
<h3><span id="Create_a_Presentation" class="mw-headline">Create a Presentation</span></h3>
<p>After selecting the Full Screen Image Template the Editor opens. The Presentation is on the right (2) and the list of (1) Placeholders within the Presentation is on the left. A Placeholder is a container of one more item like images, text, or video. You can sequence the order and timing of the content within the Placeholder.</p>
<p><a class="image" href="https://wiki.aaeon-community.com/index.php?title=File:DigitalSignage2.jpg"><img src="https://wiki.aaeon-community.com/images/thumb/3/38/DigitalSignage2.jpg/550px-DigitalSignage2.jpg" srcset="/images/thumb/3/38/DigitalSignage2.jpg/825px-DigitalSignage2.jpg 1.5x, /images/thumb/3/38/DigitalSignage2.jpg/1100px-DigitalSignage2.jpg 2x" alt="DigitalSignage2.jpg" width="550" height="289" /></a></p>
<p>A common use of digital signage is to create a slideshow of photos to display. To do so, click the Placeholder &ldquo;Image-Slideshow&rdquo; (1) on the left to see what&rsquo;s in it and then click the first item in the list to open its &ldquo;Image Settings&rdquo;. Click on &ldquo;Add a placeholder&rdquo; and select its place on the presentation. Then click on the kind of placeholder you want to upload (it can be an image, a video, a text or a widget).</p>
<p><a class="image" href="https://wiki.aaeon-community.com/index.php?title=File:DigitalSignage3.jpg"><img src="https://wiki.aaeon-community.com/images/thumb/1/18/DigitalSignage3.jpg/550px-DigitalSignage3.jpg" srcset="/images/thumb/1/18/DigitalSignage3.jpg/825px-DigitalSignage3.jpg 1.5x, /images/thumb/1/18/DigitalSignage3.jpg/1100px-DigitalSignage3.jpg 2x" alt="DigitalSignage3.jpg" width="550" height="290" /></a></p>
<p>Then click Upload Files and select an image file from your computer. An &ldquo;image&rdquo; Placeholder has a resolution of 1920x1080 and an image that is roughly that same size would work best. You can also decide to upload an entire folder full of pictures, if you want!</p>
<p><a class="image" href="https://wiki.aaeon-community.com/index.php?title=File:DigitalSignage4.jpg"><img src="https://wiki.aaeon-community.com/images/8/8a/DigitalSignage4.jpg" alt="DigitalSignage4.jpg" width="550" height="496" /></a></p>
<p>Once you are happy with the uploads, you will see all the images listed in the placeholder.</p>
<p><a class="image" href="https://wiki.aaeon-community.com/index.php?title=File:DigitalSignage5.jpg"><img src="https://wiki.aaeon-community.com/images/thumb/2/2d/DigitalSignage5.jpg/550px-DigitalSignage5.jpg" srcset="/images/2/2d/DigitalSignage5.jpg 1.5x" alt="DigitalSignage5.jpg" width="550" height="400" /></a></p>
<p>Now Save your changed Presentation by clicking &ldquo;Save&rdquo; in the bottom right button of the Presentation editor. After saving your first Presentation, you&rsquo;ll be prompted to add your first Display.</p>
<p><a class="image" href="https://wiki.aaeon-community.com/index.php?title=File:DigitalSignage6.jpg"><img src="https://wiki.aaeon-community.com/images/thumb/b/b4/DigitalSignage6.jpg/550px-DigitalSignage6.jpg" srcset="/images/thumb/b/b4/DigitalSignage6.jpg/825px-DigitalSignage6.jpg 1.5x, /images/thumb/b/b4/DigitalSignage6.jpg/1100px-DigitalSignage6.jpg 2x" alt="DigitalSignage6.jpg" width="550" height="314" /></a></p>
<p>In the Rise Vision lingo, a Display is the combination of three elements: &bull; A Rise Vision player instance, which runs on a &bull; Mini computer, which is connected to &bull; A HDMI monitor/tv/screen These three elements are collectively called a &ldquo;Display&rdquo;, and every Display has its own unique Display ID. Let&rsquo;s proceed then!</p>
<p>Click &ldquo;Add Display&rdquo; and give it a name, then click &ldquo;next&rdquo;:</p>
<p><a class="image" href="https://wiki.aaeon-community.com/index.php?title=File:DigitalSignage7.jpg"><img src="https://wiki.aaeon-community.com/images/thumb/f/fe/DigitalSignage7.jpg/550px-DigitalSignage7.jpg" srcset="/images/f/fe/DigitalSignage7.jpg 1.5x" alt="DigitalSignage7.jpg" width="550" height="572" /></a></p>
<p><a class="image" href="https://wiki.aaeon-community.com/index.php?title=File:DigitalSignage8.jpg"><img src="https://wiki.aaeon-community.com/images/thumb/9/9a/DigitalSignage8.jpg/550px-DigitalSignage8.jpg" srcset="/images/9/9a/DigitalSignage8.jpg 1.5x" alt="DigitalSignage8.jpg" width="550" height="480" /></a></p>
<p><a class="image" href="https://wiki.aaeon-community.com/index.php?title=File:DigitalSignage9.jpg"><img src="https://wiki.aaeon-community.com/images/thumb/f/f8/DigitalSignage9.jpg/550px-DigitalSignage9.jpg" srcset="/images/f/f8/DigitalSignage9.jpg 1.5x" alt="DigitalSignage9.jpg" width="550" height="752" /></a></p>
<p>Keep note of the number (the Display ID) as we will need it in the next step!</p>
<p>&nbsp;</p>
<h2><span id="How_to_install_Rise_Vision_player_software_on_your_PICO-APL4" class="mw-headline">How to install Rise Vision player software on your PICO-APL4</span></h2>
<p>You can download the installer file for Linux x64 systems by clicking on one of the link in the above screen or typing the following in an Ubuntu Terminal</p>
<pre>wget <a class="external free" href="http://install-versions.risevision.com/installer-lnx-64.sh" rel="nofollow">http://install-versions.risevision.com/installer-lnx-64.sh</a>
</pre>
<p>in both cases you need to make the installer executable by changing its permissions:</p>
<pre>chmod +x installer-lnx-64.sh
</pre>
<p>Then, execute the installer and follow the installation steps:</p>
<pre>./installer-lnx-64.sh
</pre>
<p><a class="image" href="https://wiki.aaeon-community.com/index.php?title=File:DigitalSignage10.jpg"><img src="https://wiki.aaeon-community.com/images/thumb/e/ef/DigitalSignage10.jpg/550px-DigitalSignage10.jpg" srcset="/images/thumb/e/ef/DigitalSignage10.jpg/825px-DigitalSignage10.jpg 1.5x, /images/thumb/e/ef/DigitalSignage10.jpg/1100px-DigitalSignage10.jpg 2x" alt="DigitalSignage10.jpg" width="550" height="115" /></a></p>
<p>Once you&rsquo;ve finished the installation you a Rise Vision setup window will appear</p>
<p><a class="image" href="https://wiki.aaeon-community.com/index.php?title=File:DigitalSignage11.jpg"><img src="https://wiki.aaeon-community.com/images/thumb/3/3f/DigitalSignage11.jpg/550px-DigitalSignage11.jpg" srcset="/images/thumb/3/3f/DigitalSignage11.jpg/825px-DigitalSignage11.jpg 1.5x, /images/thumb/3/3f/DigitalSignage11.jpg/1100px-DigitalSignage11.jpg 2x" alt="DigitalSignage11.jpg" width="550" height="374" /></a></p>
<p>Enter the Display ID we obtain in the previous steps and click continue. Now your system is ready.</p>
<h2><span id="How_to_loop_a_Presentation_on_your_monitor." class="mw-headline">How to loop a Presentation on your monitor.</span></h2>
<p>Once you have created a Presentation and installed the Rise Player, everything is ready! Just run the Rise Player application clicking &ldquo;Start Rise Player&rdquo;.</p>
<p><a class="image" href="https://wiki.aaeon-community.com/index.php?title=File:DigitalSignage12.jpg"><img src="https://wiki.aaeon-community.com/images/thumb/5/59/DigitalSignage12.jpg/550px-DigitalSignage12.jpg" srcset="/images/5/59/DigitalSignage12.jpg 1.5x" alt="DigitalSignage12.jpg" width="550" height="481" /></a></p>
<p>And that&rsquo;s it, your presentation will be played on your new digital signage system!</p>