## In Case of Plumbing Problems During Nitrous Flow
* **Problem:** A solenoid valve is leaking from the screw at the bottom, or it is allowing flow through even though it is closed.

    **Solution:** Close hand valve on nitrous source and dump motor.  (If ignition safety fault exists, ensure the ignition leads are disconnected from the motor before approaching.)  Using the 5/16” hex key, tighten the screw at the base of the offending SV by one eighth (1/8th) of a turn.  With the hand valve on the nitrous source closed, ensure the SV is not too tight by cycling it while listening/feeling for the click of the valve opening and closing.  If you are unsure of whether the click was loud enough, then the valve is probably over-tight.  Loosen slightly and then try again until the click improves.  The screw should be tightened until it just barely prevents the SV from opening properly, and then loosened slightly.  In other words, the screw should be as tight as possible while still allowing the SV to be opened and closed.

* **Problem:** One of the AN or NPT plumbing joints is visibly leaking, or has quickly become extremely frosty (indicating a minor leak).

    **Solution:** Close hand valve on nitrous source and dump motor.  (If ignition safety fault exists, ensure the ignition leads are disconnected from the motor before approaching.)  Disconnect offending joint, and reapply Teflon tape (one of the following choices, in order of preference: 1-2 layers of yellow, 1-2 layers of pink, 3-4 layers of white).  Ensure Teflon is wrapped in the correct direction (such that screwing the joint together tends to make the tape end lie flat, rather than bunch up).  Reconnect the joint, wrench tightening slightly past hand tight for AN joints, or ¼ to ½ turn past hand tight for NPT joints.

* **Problem:** One of the rotation joints on a metal hose is visibly leaking.

    **Workaround:** If the leak is major (a robust stream of nitrous) and on the long, insulated metal hose, there is nothing to be done.  If the leak is major and on the short metal hose, consider swapping out the spare hose (close hand valve on nitrous source and dump motor, and ensure Teflon is applied to any NPT joints as stated in the previous solution).  If the leak is minor (more of a sputter than a full stream), close hand valve on nitrous source and dump motor.  Then apply a few layers of electrical tape to the leaky area.  This may not stop the leak entirely, but it should speed up the fill time and waste less nitrous than if the tape weren’t used.

## In Case of Yellow Box Problems
* **Problem:** Ignition/Ignition safety circuits are misbehaving.

    **Example:** Ignition safety indicator light comes on when master safety is asserted, but while physical ignition safety switch is off.

    **Solution:** None at present.

    **Workaround:** Use a [multi-meter](https://github.com/UCLARocketProject/Documentation/wiki/How-Electricity-Works#how-to-use-a-multimeter-and-why) to test ignition leads voltage under the following conditions:

    <table>
<tr><td><b>Launch Box Switch Positions<br>
(All with yellow box power on)</b></td><td><b>Expected Voltage</b></td><td><b>Allowable Voltage Range</b></td></tr>
<tr><td>All switches off/false</td><td>0-2 mV</td><td>0-50 mV</td></tr>
<tr><td>Master Safety true</td><td>0-2 mV</td><td>0-50 mV</td></tr>
<tr><td>Master and Ign Safeties true</td><td>0-2 mV</td><td>0-50 mV</td></tr>
<tr><td>Ignition true only<br>(Both safeties false)</td><td>0-2 mV</td><td>0-50 mV</td></tr>
<tr><td>Master safety and Ignition true<br>(Ign safety false)</td><td>0-2 mV</td><td>0-50 mV</td></tr>
<tr><td>Ign safety and Ignition true<br>(Master safety false)</td><td>0-2 mV</td><td>0-50 mV</td></tr>
<tr><td>Master and Ign safeties, and Ignition true</td><td>12 V*<br>*(Kevin: Check it’s not 24V)</td><td>11.8-13 V</td></tr>
</table>

    If all scenarios pass, the box is safe to use.  HOWEVER: NO ONE MAY BE IN THE VICINITY OF THE MOTOR WHILE THE IGNITION LEADS ARE CONNECTED TO THE MOTOR AND THE MASTER SAFETY IS TRUE.  To perform pressure/leak testing, disconnect the ignition leads, then remove the master safety and begin the checks.

    If the voltage measured during the last check is significantly below 12V (~11.8 or lower), the batteries are dead and should not be relied upon for ignition.  If the voltage for this check is above 13V, there may be a fault somewhere in the circuit, and it should be reviewed by the electronics lead before use.

## Rules for Deciding Whether to Fire – No PT’s In Use
Filling generally takes between 3 and 8 minutes, but can range anywhere from 2 to almost 15 minutes.  In general, the colder the day, the faster the fill.  

If 15 minutes have elapsed and there is no liquid coming out of the vent line, DO NOT FIRE: assume the nitrous source has been depleted of liquid nitrous.  Close the fill valve and dump the motor, then check the pressure on the nitrous source.  If it is indeed out of liquid, the (no-flow) pressure will be significantly below where it was at the beginning of the fill; if it started at 850 psi, it will probably be below 700 psi.  


## Rules for Deciding Whether to Fire – PT’s In Use
If PT’s are in use, the rules are the same, however the PT’s provide an extra datapoint to be used in making the call to dump (if necessary).

Monitor the pressure at the tank during the fill.  If 12 minutes have elapsed and there is no liquid coming out of the vent line, take note of how the pressure is changing.  It should be slowly and steadily changing throughout the fill due to the expanding gas which reduces the temperature.  If the pressure starts changing more rapidly, this indicates that the liquid has been depleted and that it is now gas flowing through the lines.  Dump the motor and swap out the nitrous source.

## Definitions: 
* Yellow Box = Launch Control Unit
* Switch Asserted = Switch actuated/set to “true”
* Switch Box = Remote Launch Box
* Safety set to true = safety removed
* PT = Pressure Transducer
* SV = Solenoid Valve
* Solution = A permanent/proper fix for a problem
* Workaround = Not an ideal fix, but it will do until a solution can be found