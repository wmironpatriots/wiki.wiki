# B.7: Ex. 2 ~ Pivot Subsystem
In this section, we will program a simple pivot subsystem.

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-7-1.png)
> Figure A

Pivots are subsystems that rotate systems. In **Figure A**, we can see FRC 971's 2023 Robot, a 2 DOF robot. The robot has two pivot subsystems that rotate larger systems.

We will finish modeling FRC 1778's 2024 pivot for this tutorial:

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-5-1.png)

***NOTE THAT WE ARE ONLY PROGRAMMING THE PIVOT OF THE INTAKE; WE COVERED THE ROLLER CODE IN B.5***

***Please re-familiarize yourself with the robot using these resources.***
> [1778 2024 REVEAL](https://www.youtube.com/watch?v=A6M1BSTaMFw)

> [CAD LINK](https://cad.onshape.com/documents/bcbf24dd5a87e45bf4e7feb1/w/ffa6c81a1dfe71234cde9aca/e/e925d7cf2a2b03135bc67046?renderMode=0&uiState=69418757c8f85f30fa015d5e)

---

## Hardware & Mech Constants

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-7-2.png)
![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-7-3.png)
![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-7-4.png)
> Figure(s) B

***While this subsystem may use REV components, we will be substituting these with their CTRe equals.

In this subsystem we have the following hardware:
* Pivot Neo (REV) ----> Kraken x60 (CTRe)
* Throughbore Encoder (REV) ----> Throughbore Encoder (CTRe)

The power transfer of this subsystem is obviously a little complex, however since we'll just be using the throughbore encoder to measure position, we can split the ratios into 
* the ratio between the encoder shaft and the actual pivot shaft ` 32 / 16 `
* the ratio between the pivot motor and the encoder shaft ` 60 / 18 `

If you're curious about how these ratios are calculated, ask a mech lead.

When the motor rotates Counterclockwise, the pivot rotates outwards. Counterclockwise will be our positive.

---

To determine the setpoints of our subsystem, lets think about the actions we want it to do.

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-5-5.png)
![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-5-6.png)
> Figure(s) C

We can see from diagrams from the previous section, our pivot has 3 real positions:
* Stowed (fully in)
* Spitting (halfwayish out)
* Intaking (fully out)

Since this is a simulation, we'll just pretend the angles are as follows:
* STOWED = 90 DEGREES
* SPITTING = 45 DEGREES
* INTAKING = 0 DEGREES

Finally, we also need to determine an epsilon for this subsystem, just like how we did for the Flywheel subsystem. We want servo subsystems like the pivot to be very accurate and only have slight error, so we'll have an epsilon of ***2.5 Degrees***. To accomplish fast sequencing with an epsilon, we will need to heavily tune our subsystem later when testing.

---

[Previous Page: B.6](onboarding-b-6) | [Next Page: B.8](onboarding-b-8) | [Home Page](Home)
