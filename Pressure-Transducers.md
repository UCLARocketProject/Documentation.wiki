# What Does a Pressure Transducer Do?

## Basics

The pressure transducer measures pressure. It is basically a barometer that we can screw into the plumbing system and gives out voltages read by the DAQ.

## Operating Principle

A PT outputs an analog voltage when is it pressurized. Our PTs are linear, that means that there is a constant coefficient that you can multiply the voltage by to get pressure.

# Use

## With the Yellow Box

To connect the PT with the Yellow box there are special PT cables. You plug in the PTs to the box, and then the PT voltage is transmitted through the box to the DAQ, which is converted into digital data and read into the laptop. You then multiply by your calibration coefficient to get the pressure of the flow.

## Calibration

To calibrate the PTs you need to record the voltage that the PT gives you at multiple pressures and then find a line of best fit using Excel. An example dataset would look like Figure 1.