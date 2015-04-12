# Intro

The Control Box, or yellow box, is used, and broken, mostly by the Propulsion Team. We use it to fueling, launch, and basically do everything on the rocket. Our box looks like this: 

![](https://github.com/UCLARocketProject/Documentation/blob/master/pictures/box7.jpg)

### Notes

The batteries labeled SLA2 (1), SLA3 and SLA4 are really old. I don't think we have SLA1 but SLA5 and SLA6 are brand new. 2, 3, and 4 are from around 2005 and shouldn't be used for anything. They are fine when you need to activate solenoids and general fueling purposes, but the current igniter system we use (burning out a resistor) doesn't work because they cannot supply enough power to the resistors. If you try to ignite the rocket with these old batteries you will probably fail.

### Terms

Cat5/Cat6 Cables: These are both categories of ethernet cable. When a cable carries analog data (as it does here) it is not referred to as ethernet but as a Cat-N cable.

DAQ: The DAQ refers to the one located in the Launch Box (the black box). There is an overview [here on our wiki.](https://github.com/UCLARocketProject/Documentation/wiki/NI-DAQ-USB-6211). There is a second NI DAQ inside of the yellow box that is used to control thermocouples (TCs) but we don't use it right now. Don't plug it in because it draws a lot of power and it's just a drain on our batteries.

Heat Sink: The big black shapes protruding from the box. There are two. They draw heat away from the components.

Load Cell (LC): A load cell is a device used to measure force. It is basically an industrial scale. There is a wiki [article here.](https://github.com/UCLARocketProject/Documentation/wiki/Load-Cell-101-1.5k)

PCB: Printed Circuit Board.  Looks like this: ![Yellow Box PCB Overview](https://github.com/UCLARocketProject/Documentation/blob/master/pictures/box1.jpg)

Pressure Transducer (PT): A pressure sensor. A fancy, digital barometer. We have used these with the Control Box before but I don't remember how to do it.

Relay: Those orange things on the box are "relays". They act like a switch; when activated they allow a large amount of current though. That's useful so you don't have a lot of current moving around your circuit at all times in random places. These ones are used to allow a large current to actuate our SVs. They are line a transistor, but work at higher currents.

![](https://github.com/UCLARocketProject/Documentation/blob/master/pictures/box4.jpg)

Thermocouple (TC): This is a temperature measuring device. Basically a fancy digital thermometer. We have the ability to work with thermocouples using the Control Box but we haven't even tried (as of 2014-2015).

# Operating the Yellow Box

### Powering it

It's fairly complicated to power the box now that we don't have the right connectors. I will fix that, color code it, and get back to this section.

Once you flip the switch a small red LED next to the switch should light up. If it isn't lighting up then turn the power off and look at your battery wiring again. If this LED doesn't turn on then you aren't connecting the batteries correctly.

After the box is turned on the two bright green LEDs on the side of the box labeled 12V and 24V should both light up. If they do not, you have a problem. Most likely your fuse has blown. Check for continuity across the fuse. If it's broken then replace it. A broken fuse will have infinite resistance across it, a working fuse will have very low, finite resistance. If you power it on and it blows again, something has gone wrong. Look at your wiring for a short and look at the devices plugged into the box (2). 

![Fuses](https://github.com/UCLARocketProject/Documentation/blob/master/pictures/fuses.jpg)
A picture of our fuses on the box.

### Connecting the Control and Launch Boxes

If you want to work all of the SVs and the LC then all you need to connect is ports 3 and 4. There is a list of devices connected to each channel printed onto the PCB. ![](https://github.com/UCLARocketProject/Documentation/blob/master/pictures/labels.jpg)

There are multiple Cat5 and Cat6 cable bundles lying around. We use Cat6 when we connect channel 4 because that contains the Load Cell signal and we was to use nice cables for that. We use Cat5 for channel 3 because we are only carrying SV signals over that and those do not carry data. I will touch on the difference between Cat5 and Cat6 cables [in a different page.](https://github.com/UCLARocketProject/Documentation/wiki/Cat5,-Cat6,-and-Ethernet-Cables)

### Making Sure SVs and Ignition Work

SVs and Ignition are probably the most important feature of the box. To check if the SVs are working you need to power up the box. Probe across the ground and SV1 channel of the Control Box while all the switches on the Launch Box are closed. You should read 0V.

***

1) I don't know why they are called SLA. Sulfuric Lead Acid is my best guess but I really have no idea.

2) We had an issue where the fuses were blowing because the SV had a bad cable. Once we changed out the cable it stopped blowing fuses. The cable later failed completely but just be sure the are working.


