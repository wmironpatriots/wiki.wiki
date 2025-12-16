# B.4 The ServoIO & Base Subsystem Classes
Lets talk about some of the team lib subsystem classes

## The Need for the Base Subsystem Classes
Lets look at the methods we would find in the I/O layers of the 4 core subsystems.

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/subsystem-io-1.png)
> Figure A

You may notice that these subsystems seem to have extremely similar methods; when writing I/O layers for each individual subsystem we end up writing a ton of boilerplate.

To solve this, our team as created a generic servo I/O class named `ServoIO` to be used as a hardware interface. This is a generic interface that has multiple implementations, such as:
* `ServoIOKrakenFoc` ~ an interface for Kraken x60/x44 motors using FOC control
* `ServoIOKrakenSim` ~ a simulated interface for Kraken x60/x44s
* `ServoIOSparkMax` ~ an interface for Servos compat with the Rev SparkMax

In addition, we have seperated Subsystem Bases that come with existing commands and methods for the core subsystems:
* `MotorSubsystem` ~ subsystem base for any motor subsystem
* `ServoSubsystem` ~ subsystem base for a position controlled subsystem, such as an elevator or an arm
* `FlywheelSubsystem` ~ subsystem base for a Flywheel shooter subsystem

You can see the hierarchy of these classes in Fig. B

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/subsystem-io-2.png)
> Figure B

[Previous Page: B.3](onboarding-b-3) | [Next Page: B.4] | [Home Page](Home)