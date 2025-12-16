# B.4 The ServoIO & Base Subsystem Classes
Lets talk about some of the team lib subsystem classes

## The Need for the Base Subsystem Classes
Lets look at the methods we would find in the I/O layers of the 4 core subsystems.

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-4-1.png)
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

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-4-2.png)
> Figure B

## How can we actually utilize these classes?
Lets try implementing a roller subsystem. For this subsystem, the `MotorSubsystem` base should suffice.

We can build off a base by extending it:

```Java
package org.frc6423.robot.subsystems.roller;

import org.frc6423.lib.driver.MotorSubsystem;
import org.frc6423.lib.hardware.ServoIOKrakenFoc;

/** A roller subsystem; extends {@link MotorSubsystem} */
public class Roller extends MotorSubsystem {
    public Roller() {
        super(
            new boolean[0], // If we have follower motors, we must create a boolean array expressing if their direction should be reveresed. This is a blank array here since this subsystem only has one motor
            new ServoIOKrakenFoc(
                RollerConstants.CANBUS_ID, 
                RollerConstants.MOTOR_ID, 
                RollerConstants.getTalonFxConfig()
            ) // Here we define the ServoIO our subsystem will use, in this case it's the {@link ServoIOKrakenFoc}
        );
    }
}
```

You may notice that we take some values from a Constants class here by the name of `RollerConstants.java`. This file should contain all subsystem specific constants like motor ids and raw motor configurations.

[Previous Page: B.3 ~ The I/O Architecture](onboarding-b-3) | [Next Page: The Examples](onboarding-b-ex) | [Home Page](Home)