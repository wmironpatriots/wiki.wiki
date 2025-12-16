# B.1 Introduction to Subsystems
In robotics, it's often easier to consider a robot in chunks when programming. It's easier to consider how the actions of smaller units combine into a full action. 

This is the underlying idea behind subsystems; we take a collection of related hardware and consider it a unit, allowing us to simplify things to a large degree. This section will focus on different types of common subsystems along with how we program each of them.

## The fantastic 4
The core subsystems of FRC (aka the most common ones) are the roller, shooter, pivot, and elevator subsystems. These subsystems can vary depending on how they're built, however the underlying idea behind each of them stay constant

### The Roller Subsystem

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-1-1.png)

Rollers are sets of wheels usually used to manipulate game pieces by "rolling" them. While rollers are usually part of other subsystems (such as pivot intakes), it's common practice to seperate them to make writing Command-Based Logic easier, as mutex prevents us from creating clean commands for controlling both rollers and pivoting in subsystems.

### The Shooter Subsystem

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-1-2.gif)

Shooter subsytems are used to launch pieces in the air. This is often done with a flywheel, a wheel with extremely high moi.

You can read more about them from the FRCdesign pages
* [FRCDesign 2A Basic Shooter](https://www.frcdesign.org/learning-course/stage2/2A/introduction/)

### Pivot Subsystems

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-1-3.gif)

Pivot Subsystems, is just a mechanism that rotates to positions around a point within a range. They're often called arms.

### Elevator Subsystems

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-1-4.gif)

Elevators are subsystems designed to lift other subsystems. This is useful when dealing with games where things need to be placed high. 

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-1-5.gif)

There are two types of elevators: Cascade and Continuous, however you'll typically only deal with cascade. In a cascade elevator, each stage of it moves the same amount from its base.

You can read more about them from the FRCdesign pages
* [FRCDesign 2A Basic Shooter](https://www.frcdesign.org/learning-course/stage2/2D/introduction/)

[Next Page: B.2 ~ Hardware](onboarding-b-2) | [Home Page](Home)