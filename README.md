# SpikeLike
DC Power Monitor and Tools, ESP32-S3, INA226/INA228. Web interface, features both novel and slick. I've looked around, there isn't anything quite like this, my take on what I thought made sense for this kind of device, specifically as a tool for laptop troubleshooting. It isn't every feature I could think of, but it's a start. First substantial attempt at using Claude for dev, 2nd project. I began working on this half-heartedly around 3/15/26, and as I write this on 4/24/26, with minimal time as a side project, I have to admit, Claude has been simply astounding in its ability to accelerate what I can do. It's the dev team I never had. The phrase I've come to that explains what it does for me is "Ideate, Manifest", because it really is that straightforward. I'm a decades-experienced dev, and started out as an AI naysayer, having had some pitiful experiences with AI. This project changed my entire perspective, and perhaps my life, and I'm not kidding.

It took about 6 weeks to get this project to where it is, entirely as a spare time effort, and only substantially progressing in the past few weeks. Total hours? 20, 30? I'm not sure, I haven't kept track - but surely, manually coding, this wouldn't have been possible by a TEAM of devs for the minimal spare time hours I've put in. I should mention, I find myself spending more time thinking about what I want the app to do than in writing prompts and awaiting responses.

What I've learned most is how to, as I say, "Wrangle Claude". To use a metaphor, it's as if Claude drives, but you have to keep your hand on the wheel to get to where you're going, and sometimes firm up your grip or put your other hand on the wheel to inhibit some of the persistence Claude may have in doing things in less than desired ways. Once in a while, you have to stop the car, get out, and fix something on the car, before you can get where you want to go. I don't believe I could have built what I've built without prior skills and experience. AI Code Gen can create slop, absolutely. It can also create things that certainly aren't slop. It all depends very much on the hand on that guides the wheel. ;)

*** As of 4/24/2026, I'm still working on it, I'll post the source here once I've got it to a reasonable 1.0 state. ***

Hardware used in Development (prices as of 4/2026):
* Adafruit QT Py S3 w/ 2MB PSRAM (#5700) $12.50.
* Adafruit INA228 Power Monitor (#5832) $14.95.
* Generic INA226 (Amazon, misc options) approx $15.00.

For your own purposes, you only need one of either INA228 or INA226, the software auto-detects which you have.

Main Functions - Simplified Overview:
* Monitoring - Volts, Current, Power, Max capture w/ reset.
* Probing - Unique feature that automatically captures a voltage and an image intended to show where a chip is probed.
* Profiling - Ability to qualify samples of signals over time, based on expected ranges of signal.
* Signals - Ability to create signals visually.

Details

On Startup, acts as WiFi Access Point. Can be stricly used as AP, or connect via WiFi to LAN (requires your SSID / PWD).

The user interface is entirely web-based, hosted on the device. Config and Settings are stored on the ESP32-S3, you only need to set it up once.

On the config page are many options, the most critical being GPIO setup for your INA226 or INA228, and your shunt resistor value. Set the GPIO, save, the board will restart, go back to Config, and if detected, it will show which chip you have. At this point everything should work, and you should have data streaming from your ESP32-S3 to the Monitor function.

You can monitor, which is a constant stream of samples pushed to the browser app. 

You can capture, by manual trigger or threshold crossing above 0 volts. You can terminate an in-progress capture manually, or by crossing below a threshold near 0v (or any voltage, it's configurable).

You can probe, meaning bouncing around a live circuit with a probe and measuring voltages - and with the app running from your file system, you can have pictures taken as you sample ground-referenced positive voltages. The default trigger period of 50mS means you hold your probe still for 50mS, and the app will capture that voltage and a picture of where you measured that voltage (as long as your camera is pointed at it!). Image capture is directly from a camera device OR from a selectable Window on a Windows PC. The latter allows you to share your camera with other devices, all you need is a window that contains your camera feed, and it doesn't even have to be in the foreground. You can crop to the desired capture area, to get the desired portion of a window or a camera's view.

What you get with probing and image capture is a set of images with voltages, showing WHERE you measured. For a particular chip, as an example, you can capture volts and images for associated pins and / or nearby points, and save (function built into the app) the SET of volts / images as a single stand-alone HTML file, perhaps with a name specifying the chip and / or device the chip was in, effectively creating a record of what the measurements of that chip should be, voltage-wise, in a working system. Later, from that file-based repository, you can search and pull up exactly where to measure and what to compare TO (naming conventions for probing result sets is up to you!!).

You can evaluate power-on profiles, what the voltage and current does over time when a device starts. There is functionality to identify expected regions of signals (volts or amps) such that you can qualify pass / fail for voltage or current conditions at various points in time during the startup process. There is also some flexibility for variability of signal extending past a required regopm, this repositions follow-on regions according to a) the limit of the extension of the region, and b) that the signal still qualifies for the current region within this extended area. It's all very self-explanatory, the functionality is very interactive, you just have to play with it to get what it does and can do. There's also an auto-generate function that will attempt to define regions for a captured set of samples, this will get you started in setting up a pass / fail test for a power-on cycle. I've been on the fence about how far to go in complexity of configuration for this evaluation feature, but as it is today, you can have many tests, execute them all against a captured signal, and see the final results of all tests, on one page. There is a limit as to what can be stored in the 8MB of the ESP32-S3, and the app isn't exactly leaving a lot of space for user storage for things like numerous region tests.

You can also generate signals, there's a lot of functionality there, but the intention is to be able to create sample sets to test against, and even generate via a pin using the ESP32-S3's 8 bit DAC. Also perhaps of use, the ability to generate .csv files from the generated signal, with RDL format in mind, for things like AFG on a DHO924s Oscilloscope.

The UI is intended to be easy to use and self-explanatory, but I may make some YT videos showing how to use the app. Now, configuration is going to be pretty large when I'm done, that may take some documentation. Perhaps Claude can handle that... :)

About Probing with Image Capture:

Using camera and window capture functions in a browser typically requires SSL, but this software uses a different approach: It will prompt to save itself to your local hard drive as an HTML file when you attempt to use a capture source, as a means of bypassing the SSL restriction. Save to your local system and run, and when you try again to capture, the browser will prompt for permission, and all should work just fine.

