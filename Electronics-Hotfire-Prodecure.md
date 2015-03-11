## Electronics Checklist

* 2 bundles of Ethernet (Cad-5) cables.
All cables in bundle should be labeled and checked off Alex as test-ready.

* 2 flash drives (in Electronics toolbox)

* MicroUSB-USB cable

* Notebook

* Pen

* 2 multimeters (in Electronics toolbox)

* spare wiring bundles (in Electronics toolbox)

* Test Computer (Alex Omar’s laptop)

* Test Computer charger

* Load Cell

* Launch Box (Yellow Box)

* Relay Box (Black Box). Insure the USB cord is attached to the DAQ and is inside the box.

## PC, Relay Box, Launch Box, Power

Time: 5 minutes

* Find a power outlet and attach the test-computer to it via extension cord.

* Connect Relay Box to the test-computer via USB.

* The Relay Box and test-computer will be located near the bunker.

* Connect the Launch Box and the Relay Box via ethernet (Cad-5) cables. We need ports 3 and 4 connected on each box.
If the cables are not labeled the use a multimeter to test for connectivity.

* The Launch Box will be placed near the engine and fueling systems. Propulsion will specifically place it.
Completely unravel cables.


## Preliminary Testing

Time: 10 minutes

* Connect the load cell (LC) to the port on the Launch Box labeled Load Cell.

* Completely unravel the LC cable. Place LC as close to test-computer.

* Turn on Launch Box.

* Open and start loadCellControl.vi and apply a force to the load cell to see if it is responding.

* Have someone step on it, squeeze it with their hand. Just apply a series of forces.
* If you do not read these force pulses immediately insure all Cad-5 cables are connected between Relay and Launch Box, LC is connected to Launch Box Load Cell port. Insure Launch Box is powered on.

* Remove all force from the LC and set the Volt-Lbs Zero until you are reading 0lbs

* There will be noise in the system preventing you from reaching exactly 0lbs

* Notify Propulsion you are ready for LC mounting and wait.

## Load Cell Calibration

Time: 20 minutes

* At this point Propulsion should have mounted LC to test stand.

* Ensure the LC is reading 0lbs. If not, rezero the cell.

* Suspend a known, calibrated mass from the LC and adjust the Volt-Lbs Coefficient until you read the expected weight.

* Noise will prevent you from reaching the exact weight.

* Write the calibration values down. There will be a notebook onsite near the computer.

* Remove mass. Insure that the LC is reading 0lbs. If not, check all connections, and calibrate.

* If LC reads 0, it is calibrated. Terminate Program.

* Inform Propulsion they may start mounting the motor.

## Prepare for Data Recording and Test Fire

Time: 2 minutes

* Propulsion will notify you that they are ready to begin fueling.

* Turn on LabVIEW program.

* Insure we are reading the expected weight (nonzero because the motor should be mounted)

* Notify Propulsion that they may begin fueling.

## Finish Test and Secure Data

Time: 2 minutes

Wait for Propulsion to confirm the test is complete.

Terminate the LabVIEW program.

Open the file location and copy the file to both flash drives.

There will be two flash drives onsite connected to the computer.

Copy the file to Alex Omar’s phone.

Disconnect computer. Unplug power extension cords.
