## Preface

### Terms

I am going to refer to the yellow box as the Control Box and the black box as the Launch Box.

PCB: Printed Circuit Board.  Looks like this: ![Yellow Box PCB Overview](https://github.com/UCLARocketProject/Documentation/blob/master/pictures/box1.jpg)

## Intro

The Control Box is used to actuate(1) the solenoids and control fueling, read Load Cell (LC), Pressure Transducer (PT), and thermocouple (TC) data, and to generally frustrate the Propulsion team. This guide will cover basics of electricity, how to use a multimeter, and how to not die to electricity.

## Electricity and How it Works

### Conceptually

Think of electricity as a bunch of marbles in a tube. When we power a circuit with a battery (In physics we call this Electromotive Force or EMF) we are pushing these marbles through the tube. If you don't have a complete circuit then you will not be able to push any marbles through and you won't have current flowing.

Current is measured in Amperes or Amps. It is a measurement of how many electrons are moving per second. It is like the "flow rate"(2) of the marbles. When we measure batteries we talk about how much electricity the battery can supply. Your phone is probably around 4000mAh and 3.7V. That means it can run

Voltage is the measurement of "Electrical Potential". If that makes no sense that's okay no one does. Remember in Chemistry when electrons in a higher orbital has more "potential"? They could fall to a lower energy state and why doing so they would release energy. Think of gravitational potential energy. If I drop a rock it is releasing energy^3. The electrons moving through a circuit have potential as well. Think of this as the pressure of water in a pipe. If I have very high pressure and I am trying to spin a watermill I can do it, but when I do I will lose some of that pressure because it is being impeded by the watermill. Electrons do this too but instead of watermills they power lightbulbs, cell phones, electric chairs, etc.

Power is energy per second. If current is how many electrons are moving per second, and voltage is how much energy each electron has, then Energy * Number of Electrons/Seconds is energy/second and that's called power.

### How to not Die

Usually you don't have to worry about dying from DC current. You might get shocked but suck it up you're an adult. This isn't USC don't be a bitch. If someone is getting shocked with DC current (Which comes from batteries and stuff) then their muscles will contract and they will probably not die.

If someone is getting shocked by AC current (Which comes from the wall and power plants) don't touch them. Their muscles will spasm and contract back and forth as the direction of current changes. That's how you die. It is very important to not die. Instead you need to run at them with your body and tackle them. Your momentum should carry you both out of the way of the electricity so if you start to spasm you will still move away. You can also get a big stick and hit them away from the electricity. Don't go near electricity that isn't shielded. Don't touch live wires (usually).

## Working with Electricity

### How to Use a Multimeter and Why

* If you need to tell is a circuit is connected or if power is flowing to a part of the circuit you can use a multimeter.

* To check if two parts are connected you need to make sure that there is no electricity in that part of the circuit. The circuit can be turned on or off, but if there is electricity in that part it will ruin your measurement. Set the multimeter to Resistance Mode. That is denoted by the Ω. If you measure across a wire and you get 0 resistance (measured in Ohms) that means electricity can move freely across the wire. Then they must be connected. **DO NOT DO THIS OVER AN EXPLOSIVE CHARGE! YOU MIGHT EXPLODE.** The multimeter sends a small amount of current over the charge to test if there is a circuit. If you send it over it might blow the charge. It *probably* won't happen but I get a kick out of freaking out future members.

* To check if there is power flowing you can use the Voltage Mode. The circuit must be powered for there to be electricity flowing. Measure across the Ground (labeled GND on our board) and whatever you want to measure. If you want to measure SV3 then you put one metal probe on the SV3 wire and the other on the GND wire. All of the Grounds on the box are connected so it does not matter which one you use. It also does not matter which probe goes where. If you do it backwards it will measure negative voltage but whatever same shit. If your solenoid is not actuated you will read 0V across the circuit. You might read like 4mV but whatever that's irrelevant. Once you actuate it you should read 12V or something. Maybe 24V.

***

1) I don't know why they use the word actuate. I didn't make it up I just go with it.

2) I don't really understand fluids so if my analogies don't make sense that's why.

3) That energy is stored in the gravitational field of the Earth. That's what a professor told me.