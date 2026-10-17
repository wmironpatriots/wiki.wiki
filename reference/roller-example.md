# Roller Subsystem: Detailed Example

> **Reference:** these are code examples. The assignments in [B](onboarding-b) and [C](onboarding-c) list the work to submit.

> Check the WPILib and vendor API versions in your project before using these snippets. Some imports and constructors may need updating.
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
* Roller Motor (REV)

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
The constants class contains the mechanism's configuration. In this section, there will be various code comments with the `!!!` symbols. This signifies that the comment exists only to guide you through this tutorial and should not be included in your actual code.

The `RollerConstants.java` class goes in `src/main/java/org/frc6423/robot/subsystem/intake`

```Java
package org.frc6423.robot.subsystem.intake;

import com.ctre.phoenix6.configs.TalonFXConfiguration;
import com.ctre.phoenix6.signals.InvertedValue;
import com.ctre.phoenix6.signals.NeutralModeValue;
import edu.wpi.first.units.measure.Voltage;
import org.frc6423.robot.Robot;

public class RollerConstants {

    /** Motor Constants */

    public static final String CANBUS_ID = "SOUP"; // !!! All non-drive related Krakens will be located on the superstructure CAN bus with the ID of SOUP

    public static final int ROLLER_ID = 0; // !!! This value represents the CAN ID of the roller motor. This is a value you must find from your team's matrice which contains all motor information

    /** Speed Constants */

    public static final Voltage SPEED_INTAKING = Volts.of(0.1);

    public static final Voltage SPEED_SPITTING = Volts.of(-0.1);

    /** Configs */

    // !!! Here we define the RAW MOTOR CONFIGURATION for a Kraken x60 using CTRe's API
    public static TalonFXConfiguration getTalonFxConfig() {
        var config = new TalonFXConfiguration();

        config.Audio.BeepOnBoot = true; // Example preference, not a universal requirement
        config.Audio.BeepOnConfig = true; // !!! same as before

        config.MotorOutput.NeutralMode = NeutralModeValue.Brake; // Choose brake/coast for the mechanism
        config.MotorOutput.Inverted = InvertedValue.Clockwise_Positive; // !!! Remember from before, we derived the positive direction to be clockwise

        // !!! See the project's hardware configuration and current-limit guidance
        config.CurrentLimits.SupplyCurrentLimitEnable = Robot.isReal();
        config.CurrentLimits.SupplyCurrentLimit = 40.0;
        config.CurrentLimits.SupplyCurrentLowerLimit = 40.0;
        config.CurrentLimits.SupplyCurrentLowerTime = 0.1;

        // !!! See the project's hardware configuration and current-limit guidance
        config.CurrentLimits.StatorCurrentLimitEnable = true;
        config.CurrentLimits.StatorCurrentLimit = 40.0;

        // Example configured voltage bounds; available output depends on supply voltage
        config.Voltage.PeakForwardVoltage = 12.0;
        config.Voltage.PeakReverseVoltage = -12.0;

        return config;
    }
}
```


## Subsystem Class
The `Roller.java` class goes in `src/main/java/org/frc6423/robot/subsystem/intake`

This file will serve as the subsystem's public interface.

```Java
import org.frc6423.lib.driver.MotorSubsystem;
import org.frc6423.lib.hardware.ServoIOKrakenFoc;

public class Roller extends MotorSubsystem {
    public Roller() {
        super(
            new boolean[0], // !!! should always be like this unless you're dealing with a multi-servo couple subsystem
            new ServoIOKrakenFoc(
                RollerConstants.CANBUS_ID,
                RollerConstants.ROLLER_ID,
                RollerConstants.getTalonFxConfig())); // !!! Create new Servo interface for a Kraken x44/60 with FOC enabled
    }
}
```


Congrats, you've created the `Roller` subsystem

## Multi-Motor Roller Subsystems?
When dealing with a complex roller subsystem with many rollers, it may be useful to create a coupled roller subsystem.

> RollerConstants.java (revisted)
```Java
...

public class RollerConstants {

    /** Motor Constants */

    public static final String CANBUS_ID = "SOUP";

    public static final int PARENT_MOTOR_ID = 0;

    public static final int CHILD_MOTOR_ID = 1;

    public static final boolean[] FOLLOWERS_REVERSE = {false}; // !!! for each follower (in this case only one), we must specify whether it should copy the motion of the parent in the opposite direction

    ...
```

> Roller.java (revisted)
```Java
import org.frc6423.lib.driver.MotorSubsystem;
import org.frc6423.lib.hardware.ServoIOKrakenFoc;

public class Roller extends MotorSubsystem {
    public Roller() {
        super(
            RollerConstants.FOLLOWERS_REVERSE,
            new ServoIOKrakenFoc(
                RollerConstants.CANBUS_ID,
                RollerConstants.PARENT_MOTOR_ID,
                RollerConstants.getTalonFxConfig()),
            new ServoIOKrakenFoc(
                RollerConstants.CANBUS_ID,
                RollerConstants.CHILD_MOTOR_ID,
                RollerConstants.getTalonFxConfig()));
    }
```


[Mechanism Examples](onboarding-b-ex) | [Reading: B.7](onboarding-b-7) | [Home Page](Home)
