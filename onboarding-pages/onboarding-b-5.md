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

In this subsystem we have the following hardware:
* Roller Motor (NEO)

A single NEO motor is pulley/gear rigged to all polycarb rollers in this subsystem, which makes things extremely easily for us.

***IMPORTANT: While this subsystem may use a NEO motor, we will be pretending it's a Kraken x44 instead since we no longer use NEO motors post-2025***

---

## Mechanical Considerations

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-5-3.png)

---

## Subsystem Actions
To determine the setpoints of our subsystem, lets think about the actions we want our subsystem to do.

#### Intaking
Obviously the main point of the intake roller subsystem is to collect notes (the orange ring game pieces).

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-5-4.png)

[Previous Page: B.4](onboarding-b-4) | [Next Page: B.6] | [Home Page](Home)