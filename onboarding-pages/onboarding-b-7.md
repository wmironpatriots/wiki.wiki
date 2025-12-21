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
![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-7-4.png)
![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-7-3.png)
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
## Subsystem Constants
Lets implement a constants class for our subsystem. In this section, there will be various code comments with the `!!!` symbols. This signifies that the comment exists only to guide you through this tutorial and should not be included in your actual code.

Create a new file called `PivotConstants.java` in the path `src/main/java/org/frc6423/robot/subsystem/intake`

> PivotConstants.java
```Java
package org.frc6423.robot.subsystem.intake;

...

public class PivotConstants {

    /** MOTOR */

    public static final String CANBUS_ID = "SOUP";

    public static final int MOTOR_ID = 5;

    public static final int ENCODER_ID = 6;

    /** MECH */

    public static final double MOTOR_TO_ENCODER = 60 / 18;
    
    public static final double ENCODER_TO_MECH = 32 / 16;

    /** POSE */

    public static final Angle EPSILON = Degrees.of(2.5);
    public static final Angle ENCODER_OFFSET = Degrees.of(69); // !!! ABS encoders always have a measurable offset

    public static final Angle POSITION_MAX = Degrees.of(90);

    public static final Angle POSITION_STOWED = Degrees.of(90);
    public static final Angle POSITION_SPITTING = Degrees.of(45);
    public static final Angle POSITION_INTAKING = Degrees.of(0);

    public static final Angle POSITION_MIN = Degrees.of(0);

    /** CONFIG */

    public static TalonFXConfiguration getTalonFxConfig() {
        var config = new TalonFXConfiguration();

        config.Audio.BeepOnBoot = true;
        config.Audio.BeepOnConfig = true;

        config.MotorOutput.NeutralMode = NeutralModeValue.Brake;
        config.MotorOutput.Inverted = InvertedValue.CounterClockwise_Positive;

        config.CurrentLimits.SupplyCurrentLimitEnable = Robot.isReal();
        config.CurrentLimits.SupplyCurrentLimit = 40.0;
        config.CurrentLimits.SupplyCurrentLowerLimit = 40.0;
        config.CurrentLimits.SupplyCurrentLowerTime = 0.1;

        config.CurrentLimits.StatorCurrentLimitEnable = true;
        config.CurrentLimits.StatorCurrentLimit = 80.0;

        config.Voltage.PeakForwardVoltage = 12.0;
        config.Voltage.PeakReverseVoltage = -12.0;

        config.SoftwareLimitSwitch.ForwardSoftLimitEnable = true;
        config.SoftwareLimitSwitch.ForwardSoftLimitThreshold = POSITION_MAX.in(Revolutions);

        config.SoftwareLimitSwitch.ReverseSoftLimitEnable = true;
        config.SoftwareLimitSwitch.ReverseSoftLimitThreshold = POSITION_MIN.in(Revolutions);

        config.Feedback.FeedbackRemoteSensorID = 6;
        config.Feedback.FeedbackRotorOffset = ENCODER_OFFSET.in(Revolutions);

        config.Feedback.RotorToSensorRatio = MOTOR_TO_ENCODER;
        config.Feedback.SensorToMechanismRatio = ENCODER_TO_MECH;
        config.ClosedLoopRamps.TorqueClosedLoopRampPeriod = 0.1;

        config.Slot0.GravityType = GravityTypeValue.Arm_Cosine;
        config.Slot0.kG = 0.0;
        config.Slot0.kS = 0.0;
        config.Slot0.kV = 0.0;
        config.Slot0.kA = 0.0;
        config.Slot0.kP = 0.0;
        config.Slot0.kI = 0.0;
        config.Slot0.kD = 0.0;

        config.MotionMagic.MotionMagicCruiseVelocity = 80;
        config.MotionMagic.MotionMagicAcceleration = 160;
        config.MotionMagic.MotionMagicJerk = 1600;

        return config;
    }
}
```

You can commit this as following:

```
git add .

git commit -m "create Intake Pivot Subsystem Constants class" -s
```

## Subsystem class
Create a new file called `Pivot.java` in the path `src/main/java/org/frc6423/robot/subsystem/intake`

> Pivot.java
```Java
package org.frc6423.robot.subsystem.intake;

...

public class Pivot extends ServoSubsystem {

    /** SETPOINT */

    public static final Setpoint SETPOINT_STOWED = Setpoint.withProfiledPosition(PivotConstants.POSITION_STOWED);

    public static final Setpoint SETPOINT_SPITTING = Setpoint.withProfiledPosition(PivotConstants.POSITION_SPITTING);

    public static final Setpoint SETPOINT_INTAKING = Setpoint.withProfiledPosition(PivotConstants.POSITION_INTAKING);

    /** CONSTRUCTOR */

    public Pivot() {
        super(
            false, 
            new TaringConfig(), 
            PivotConstants.EPSILON,
            new boolean[0],
            new ServoIOKrakenFoc(
                PivotConstants.CANBUS_ID, 
                PivotConstants.MOTOR_ID, 
                PivotConstants.getTalonFxConfig()));
    } 

    // !!! Converts angle into a Rotation2d obj used by visualizer code
    public Rotation2d getRotation2d() {
        return Rotation2d.fromDegrees(getAngle().in(Degrees));
    }
}
```

[Previous Page: B.6](onboarding-b-6) | [Next Page: B.8](onboarding-b-8) | [Home Page](Home)
