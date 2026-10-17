# Flywheel Subsystem: Detailed Example

> **Reference:** these are code examples. The assignments in [B](onboarding-b) and [C](onboarding-c) list the work to submit.

> Check the WPILib and vendor API versions in your project before using these snippets. Some imports and constructors may need updating.
In this section, we will program a simple flywheel subsystems.

Flywheels are large wheels that spin at high velocities to launch gamme pieces at a high velocity. These wheels often have a high Moment of Inertia so they can easily store rotational energy, allowing for consistancy when shooting game pieces.

We will be modeling the flywheel component of the 1678 2022 shooter.

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-6-1.png)

***Please familiarize yourself with the robot using these resources.***
> [1678 2022 REVEAL](https://www.youtube.com/watch?v=RiUaItTKomU)

> [CAD LINK](https://cad.onshape.com/documents/5171f477c0b2b518f0252641/w/cbf30882b3a7cbd588a0ad5a/e/a8d11c6d37daaefe163e2d01?renderMode=0&leftPanel=false&uiState=69478e49e4dd8a0937680b06)

---

## Hardware & Mechanical Considerations
![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-6-2.png)
> Figure A 

In this subsystem, we have the following hardware:
* Flywheel Motor 1
* Flywheel Motor 2 

Since these motors run the same pulley system, this is a ***coupled motor set*** (a set of motors that will run the same output).

Taking a quick glance at the net system, we can see that the flywheel isn't the only component that recives the rotational motion; the pulleys are also rigged to the top rollers of the hood. This serves as an ***anti-spin*** measure, as in Rapid-React balls with too much spin would end up bouncing out of the Hub.

For a flywheel subsystem, ***we want the system to run at a certain velocity***, meaning we must consider how speed is transformed throughout the system. In this instance, this is relativelys simple as the bottom two pulleys and the top one have 24 teeth each; the system has a 1:1 ratio and ***the flywheels will spin at exactly the same angular velocity the motors spin at***. This is consistant with the hood rollers as the pulley between them and the flywheel is also 1:1. If you want to learn more about calculating rations for gears/pulleys, read these FRCdesign pagees:
* https://www.frcdesign.org/learning-course/stage1/1B/introduction/

We know that pulley preserve both power and angular motion, so ***when the motors spin counterclockwise, the flywheel will spin counter clockwise***. The pulley transfering power to the hood rollers goes into a gear system to flip the angular motion to clockwise.

When the flywheels spin clockwise, the ball will go outwards. Clockwise will be our positive.

One last thing: we can try our best to get a motor to run at an angular velocity of 4000 [RPM], however in the real world it will never be at exactly this speed. We need to account for the error and define a range of acceptable error from a setpoint with an epsilon. An epsilon is the greatest acceptable error from the setpoint, essentially if the following condition is fullfilled:
```
    epsilon > absolute-value-of(setpointVelocity - actualVelocity)
```

Epsilons can be quite large in the case of shooter subsystems. In this case, we'll go with an epsilon of +/- 500 [RPM]

---

### Subsystem Actions

The flywheel is extremely simple in terms of actions. We only want to spin up the system to a certain velocity and hold the velocity until we feed it a ball. The flywheel controls speed; the coordinated shooting sequence must still decide when to feed and when to stop. See [B.9](onboarding-b-9) for readiness timing.

---
## Subsystem Constants
The constants class contains the mechanism's configuration. In this section, there will be various code comments with the `!!!` symbols. This signifies that the comment exists only to guide you through this tutorial and should not be included in your actual code.

The `ShooterConstants.java` class goes in `src/main/java/org/frc6423/robot/subsystem/shooter`

> ShooterConstants.java
```Java
package org.frc6423.robot.subsystem.shooter;

...

public class ShooterConstants {

    /** HARDWARE */

    public static final String CANBUS_ID = "SOUP"; // !!! All non-drive related Krakens will be located on the superstructure CAN bus with the ID of SOUP

    // !!! Under you'll find the ids for both motors powering the system. We will designate one as the leader motor which we send signals to and one as the follower, which watches and copies what the leader does
    public static final int LEADER_ID = 1;
    
    public static final int FOLLOWER_ID = 2;

    public static final boolean[] FOLLOWERS_REVERSE = {false};

    /** MECH */

    // !!! if pulleys are ever changed, it's nice to have a single value to change
    public static final double RATIO = 1.0 / 1.0; 

    /** SPEED */

    public static final AngularVelocity EPSILON = RevolutionsPerSecond.of( 500.0 / 60.0 );

    /** CONFIG */
    public static final TalonFXConfiguration getTalonFxConfig() {
        var config = new TalonFXConfiguration();

        config.Audio.BeepOnBoot = true;
        config.Audio.BeepOnConfig = true;

        config.MotorOutput.NeutralMode = NeutralModeValue.Brake;
        config.MotorOutput.Inverted = InvertedValue.Clockwise_Positive;

        config.CurrentLimits.SupplyCurrentLimitEnable = Robot.isReal();
        config.CurrentLimits.SupplyCurrentLimit = 40.0;
        config.CurrentLimits.SupplyCurrentLowerLimit = 40.0;
        config.CurrentLimits.SupplyCurrentLowerTime = 0.1;

        config.CurrentLimits.StatorCurrentLimitEnable = true;
        config.CurrentLimits.StatorCurrentLimit = 100.0;

        config.Voltage.PeakForwardVoltage = 12.0;
        config.Voltage.PeakReverseVoltage = -12.0;

        config.Feedback.SensorToMechanismRatio = RATIO;
        config.ClosedLoopRamps.TorqueClosedLoopRampPeriod = 0.1;

        config.Slot0.kS = 0.0;
        config.Slot0.kV = 0.0;
        config.Slot0.kA = 0.0;
        config.Slot0.kP = 0.0;
        config.Slot0.kI = 0.0;
        config.Slot0.kD = 0.0;

        config.MotionMagic.MotionMagicAcceleration = 400;
        config.MotionMagic.MotionMagicJerk = 4000; // !!! jerk is the derivative of accel

        return config;
    }
}
```


## Subsystem Class
> Shooter.java
```Java
package org.frc6423.robot.subsystem.shooter;

...

public class Shooter extends FlywheelSubsystem {
    public Shooter() {
        super(
            ShooterConstants.EPSILON,
            ShooterConstants.FOLLOWERS_REVERSE,
            new ServoIOKrakenFoc(
                ShooterConstants.CANBUS_ID,
                ShooterConstants.LEADER_ID,
                ShooterConstants.getTalonFxConfig()),
            new ServoIOKrakenFoc(
                ShooterConstants.CANBUS_ID,
                ShooterConstants.FOLLOWER_ID,
                ShooterConstants.getTalonFxConfig()));
    }
}
```


[Mechanism Examples](onboarding-b-ex) | [Reading: B.9](onboarding-b-9) | [Home Page](Home)
