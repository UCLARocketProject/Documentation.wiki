* Cat5 and Cat6 are categories ethernet cable. Ethernet is what we call the cable when it is carrying digital data but because ours are carrying analog data (or power) we call them by their category name.

* Cat5 is a category 5 cable. It is completely compatible with Cat6 but the internal wiring is not shielded. That means it is more susceptible to EM interference from the air conducting into the cable.

* Cat6 is completely shielded. The metal casing seen here ![](http://webpage.pace.edu/ms16182p/networking/wired.jpg) 

around the connector is the end of the shielding. You need to ground this to our box or else it will cause more interference within the cables, but if you ground it then it will pull all the interference away from the cables.

* When we transmit load cell data (channel 4) we use a Cat6 cable because we don't want our signal to get a lot of noise but when we are just actuating solenoids it doesn't matter if we use cat6 or cat5.

### Grounding Cat6 Cables

If you look at the Cat5 port 4 on our Control Box you will see a small, black wiring running from the inside of the connector to the ground. This is the ground for our shielding. It is soldered to the metal casing around the cable to allow us to pull interference away from the cable.