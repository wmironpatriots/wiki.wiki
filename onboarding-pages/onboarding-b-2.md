# B.2 Hardware
> NOTE: this page is marked for a rewrite as it has been deemed lacking
Since subsystems are collections of hardware, we need to understand common types of hardware found in subsystems. For the purpose of writing software, we only care about the **electrical hardware components** in a subsystem.

Hardware can be divided into two catagories: **Inputs & Outputs**.

# Output Hardware
## Servo Motors

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-2-1.png)

The main type of output device used in modern FRC are servo motors. Motors convert electrical energy into angular movement. The main type of servo we use is the Kraken x44/x60. What makes these motors a servo is the fact that they come with many integrated sensors for deriving the position, velocity, temperature, and more of a motor. The main integrated sensor is its relative encoder, which you can read more about in the encoder section.

# Input Hardware
Input hardware, aka sensors, are used to derive information about the robots state that can then be used to control desired output. There are many sensors that we use on the robot that we must consider.

## Limit Switches (digital sensor)

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-2-2.png)

A limit switch are a simple digital sensor that returns 1 when pressed and 0 when not. These can be used for various things, like detected when a mechanism hits the button at its homing point, or checking when a game piece has reached a location

Limit switches aren't used that often in modern FRC due to their fragility. 

## Beambreak Sesnors (digital sensor)

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-2-3.png)

A beambreak has two parts: an emitter and a reciver. The emitter shoots out a beam that is recived by the reciver accross from it. When the reciver can see the beam, it returns as 1, else it returns as 0.

Beambreaks can be useful for telling when a game pieces passes through a certain point. 

## Encoders

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-2-4.png)

Encoders are devices that measure rotational position. We usually use them to measure things like the rotational position of swerve pivot motors and arm motors. However, we also utilize them for things like measuring the speed of a flywheel motor and the position of an elevator. In modern FRC, most servos such as the Kraken come with an integrated encoder called a relative encoder.

Relative encoders always measure displacement from their initialization position, aka the position they were at when turned on. This can be frustrating when dealing with a mechanism like an arm, where we must precicly move it to a position relative to a fixed point.

This is where absolute encoders come in. ABS encoders store positions physically, with something like a magnet. ABS encoders can store a position between 0-360 degrees, making them suitable for mechanisms like arms. However, when dealing with mechanisms such as elevators where the motor rotates past 360 degrees, ABS encoders are absolutely useless. Instead we must use a zeroing method and rely on a relative encoder.

[Previous Page: B.1 ~ Intro to Subsystems](onboarding-b-1) | [Next Page: B.3 ~ The I/O Architecture](onboarding-b-3) | [Home Page](Home)