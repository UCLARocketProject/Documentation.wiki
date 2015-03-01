## Hybrid Engine Efficiency Loss

Apparently, the only issue that I could find with the efficiency of hybrid engines mid-flight
arises from a renowned characteristic of hybrid engines known as the “Oxidizer-to-Fuel Ratio
Shift”, or the O/F Shift. The Oxidizer-to-Fuel Ratio, or O/F, takes into account the proportion of
the oxidizer flow rate to the instantaneous burn area. Since with most hybrid engines the
oxidizer flow rate is held constant, the changes of the instantaneous burn area affect the thrust
of the engine. The way that burning area can be controlled is through the geometry of the fuel
port, or the channel through which the oxidizer flows through the solid propellant. There are four
typical types of fuel ports:

Tubular (A), Star (B), Cruciform (C), and Rod and Tube (D)

![](https://hybridrocketengine.files.wordpress.com/2014/06/fuel-grain-patterns2.png)

As the burning area changes, the amount of thrust generated varies. This effect can be
exploited to select or design fuel port geometries which give a favorable thrust curve for the
mission to be performed by the rocket. The thrust characteristics of each fuel port geometry are
as follows:

* A: Thrust increases progressively over time
* B: Thrust is produced fairly constantly until the fuel is used up
* C: Thrust decreases progressively over time
* D: Thrust develops relatively constantly until the inner rod becomes used up, causing the thrust to drop quickly

Now, the O/F Shift is the result of the instantaneous burning area varying while the oxidizer flow
rate is held constant. In the simple case of a tubular grain geometry, the instantaneous burning
area increases as the exposed surface of the fuel regresses. This causes the O/F ratio to
decrease, which in turn results in a rich combustion mixture. An overly rich O/F mixture has the
potential of causing power loss, fouled components, and incomplete combustion of the fuel
grain. 

On the other hand, a grain geometry like the cruciform sees a loss of instantaneous
burning area as the grain pattern regresses. If the oxidizer flow rate is held constant during the
burn, the O/F ratio will increase and the engine will suffer from a lean O/F mixture. Lean
mixtures have higher efficiency than rich mixtures due to more complete fuel burn, but the
resulting high temperatures can inflict damage to sensitive parts.
Essentially, fuel port design affects the O/F Shift which decreases the efficiency of the
engine. However, the O/F Shift can possibly be mitigated through regulating the delivery of
oxidizer to the fuel. An adaptive injector can respond to a change in the O/F ratio by increasing
or decreasing the flow rate of the oxidizer. I included some minor excerpts from some
documents I used for resource. Please feel free to read them as they include some other factors
to take into consideration when designing hybrid engines, such as the high Length/Diameter
Ratio of hybrid engines that is a resultant of the low fuel-regression rate of hybrid engines.

***

A hybrid engine ignites a mixture of fluid oxidizer and solid fuel to generate a stream of hot, high
pressure gases. These hot gases are directed to the nozzle by the fuel port, which channels the
gases. Since the fuel port is cut from the solid fuel grain, the cross-sectional area of the fuel port(s)
changes as the combustion reaction uses up the solid fuel. 

![](https://hybridrocketengine.files.wordpress.com/2014/06/graphic-markup-31.jpg)

***

##Important Design Parameters

### Propellant Density

The mass density of the propellant is an important parameter used in the calculation of ideal thrust
output and overall engine performance. The above formula holds only for homogeneous materials;
when determining the mass density of the propellant I plan to compare the empirical and theoretical
values. The difference will indicate the relative amount of impurities or imperfections in the rod.

![](https://hybridrocketengine.files.wordpress.com/2014/06/propellant-density.jpg)

### Volumetric Loading Fraction

The volumetric loading fraction is an indication of the amount of solid fuel relative to the amount of
space available for fuel in the in the combustion chamber. It also represents the volumetric efficiency
of the engine. As can be seen in the formula below, the total impulse delivered by the engine relative
to the maximum deliverable impulse is a measure of the volumetric loading fraction. We then note
that using multiple fuel ports to increase the available burning area (encouraging high regression
rates) leads to an engine with poor volumetric efficiency. From this we can appreciate the
importance of optimizing the chemical pairing of the oxidizer and fuel grain in order to maximize the
regression rate of the fuel.

![](https://hybridrocketengine.files.wordpress.com/2014/06/volume-loading-fraction.jpg)

### Port Area to Throat Area Ratio

In his online article on propellant grain theory, Richard Nakka cautions that severe core stripping is
likely to occur if the ratio of port area to throat area reaches one. This is due to the flow velocity
through the fuel port being equal to the velocity through the nozzle throat (which is sonic if
supersonic exhaust is achieved – more on nozzle theory in a later post). For this reason, a
ratio which yields significant core-stripping is avoided in design. Charts of erosive burning port-tothroat
area ratio values are available for a few common fuels. When using propellants for which the erosive burning ratio value has not been established, Nakka recommends a port-to-throat area ratio
between 2.0 and 3.0 depending on the length/diameter ratio of the fuel grain.

![](https://hybridrocketengine.files.wordpress.com/2014/06/port-area-to-throat-area-ratio.jpg)

### Grain Length to Grain Diameter Ratio

Nakka also comments on the ratio of grain length-to-grain diameter ratio, stating that as the ratio
increases, erosive burning effects start to become a problem within the fuel port. This problem arises
due to a mass flow differential along the length of the fuel port. Nakka suggests that a way to
minimize these effects in a long fuel grain or narrow fuel port is to utilize a tapered or stepped fuel
port profile along the long axis of the fuel grain. This profile will compensate for the longitudinal mass
flow differential by modifying the cross-sectional area as the flow travels towards the nozzle.

![](https://hybridrocketengine.files.wordpress.com/2014/06/length-diameter-ratio.jpg)

## Sources

[https://hybridrocketengine.files.wordpress.com/2014/06/fuel-grain-patterns2.png](https://hybridrocketengine.files.wordpress.com/2014/06/fuel-grain-patterns2.png)

[http://www.hindawi.com/journals/ijae/2012/649753/](http://www.hindawi.com/journals/ijae/2012/649753/)

By Aaron Tiscareno