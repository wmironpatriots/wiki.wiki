# B.5: Ex. 1 ~ Roller Subsystem
<!-- TODO -->
In this section, we will program a simple roller subsystem. Out of all the subsystems, roller subsystems are the easiest to program.

We will be modeling the roller component of the 1778 2024 pivot intake:

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-5-1.png)

***NOTE THAT WE ARE ONLY PROGRAMMING THE ROLLERS OF THE INTAKE, NOT THE PIVOT***

***Please familiarize yourself with the robot using these resources.***
> [1778 2024 REVEAL](https://www.youtube.com/watch?v=A6M1BSTaMFw)

> [CAD LINK](https://cad.onshape.com/documents/bcbf24dd5a87e45bf4e7feb1/w/ffa6c81a1dfe71234cde9aca/e/e925d7cf2a2b03135bc67046?renderMode=0&uiState=69418757c8f85f30fa015d5e)

---

## Hardware

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-5-2.png)
> Figure A

In this subsystem we have the following hardware:
* Roller Motor (NEO)

A single NEO motor is pulley/gear rigged to all polycarb rollers in this subsystem, which makes things extremely easily for us.

***IMPORTANT: While this subsystem may use a NEO motor, we will be pretending it's a Kraken x44 instead since we no longer use NEO motors post-2025***

---

## Mechanical Considerations

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-5-3.png)
> Figure B

Lets look at the mechanical rigging of the roller subsystem (Fig B). Almost the entire rigging is done using pulleys and belts, aside from bottom roller, which is connected to a gearbox.

We can infer the following from the rigging:
* Since belts and pulleys preserve motion, all rollers (excluding the bottom) will rotate in the same direction as the motor
* ***The last roller's motion is flipped***

When configuring our motor, we need to pick the positive direction for the motor. Since we want the positive direction to be when the rollers are pulling the game piece into the robot, this would mean **Clockwise is positive**.

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-5-4.png)

---

## Subsystem Actions
To determine the setpoints of our subsystem, lets think about the actions we want our subsystem to do.

#### Intaking
Obviously the main point of the intake roller subsystem is to collect notes (the orange ring game pieces).

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-5-5.png)
> Figure C

In figure C, we can see the gist of this sequence:
* The seperate Intake Pivot Subsystem pivots the entire intake outwards
* While the intake is outwards the robot drives towards the note with the Roller Subsystem rolling inwards (positive)
* Note catches and gets pulled in

The only thing that the Intake Roller Subsystem does is spin inwards (positive). Neat.

#### Spitting
Spitting is when an intake outakes a game piece to prevent jaming or give game pieces to other alliance members.

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-5-6.png)
> Figure D

In Figure D we can see the full spit sequence:
* The Intake Pivot Rotates to the spit angle
* The Intake Rollers run at a fast outwards (negative) speed

The only thing that the Intake Roller Subsystem does is spin outwards. Neat.

---
## Subsystem Constants

[Previous Page: B.4](onboarding-b-4) | [Next Page: B.6] | [Home Page](Home)