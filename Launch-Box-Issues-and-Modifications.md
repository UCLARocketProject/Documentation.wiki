# Issues Encountered

### There is no power running to the 12V pins on the box

**Characteristics:** There was power running to the box but the 12V and 24V LEDs were not lighting up. The batteries were working and the red light for the ON switch was lit. There was no power to the 12V pins on the box.

**Diagnosing:** We powered the box on and checked the voltage across the 12V line and GND and we read 0V. We powered off the box and test for connectivity across the 24V fuse. There was no connectivity in the fuse so we knew it was blown. The 24V power line supplies power to the 12V regulator.

**Solution:** Replace the fuse with another. For our system, one of the cables connecting the box to the SV was broken and causing power surges that would lead to the blown fuse. We disconnected and reconnected the cable from the SV and it worked. We were not able to reproduce the problem. The cable failed shortly afterwards and was replaced.

**Date Encountered:** 3/21/15

### The 12V and 24V LEDs are flickering

**Characteristics:** See above.

**Solution:** Probe across your batteries to test for voltage. You should read something between 25.5V and 22V. Anything lower than 23.5V means your batteries are dying. Just charge them.

**Date Encountered:** Constantly

# Modifications

### Removed the red ignition LED

**Reason:** We needed a way to synchronize the camera for hotfire with the ignition sequence from the launch box.

**Modification:** We desoldered the LED from the board and replaced it with a new one connected to longer wires.

**Date:** 3/21/15

