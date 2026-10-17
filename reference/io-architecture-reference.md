# I/O Architecture: Extended Example

> **Reference:** these are code examples. The assignments in [B](onboarding-b) and [C](onboarding-c) list the work to submit.

> Check the WPILib and vendor API versions in your project before using these snippets. Some imports and constructors may need updating.

This architecture separates two main components:
* ***The Hardware Interface***
* ***The Public Interface***

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-3-1.png)
> Figure A

The ***Hardware Interface (aka the I/O layer)*** is the layer containing code used to interact with hardware. For example, this layer could contain code for reading sensors or controling motors.

The ***Public Interface*** is the layer contains code that the rest of the robot can use to actually control the subsystem. For example, this layer could contain code for holding the subsystem at a speed or position until it detects something.

Seperating our subsystem code into layers like this not only improves readability, but it also allow us to easily add simulation support for our code.

![img-info](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-3-2.png)
> Figure B

As shown in **Fig. B**, our ***I/O layer*** will be a Java Interface listing all hardware interaction methods (Ex. `setMotorVolts(double volts)`, `limitSwitch()`, etc.). We can create different version of this layer for different hardware; we can have an implementation for our real robot's hardware and we can have one for our physics simulator.

This allows our simulation to be extremely useful for testing logic and sequencing. Since the underlying I/O logic is the only varying code between layers, there is a very good chance that when we transition between simulation hardware to real hardware, debugging time will be reduced.

## An example
Here is a lowly fleshed example to help you digest this concept. In the example, we are programming a simple intake roller subsystem.

> IntakeHardware.java
```Java
/** The base interface for the I/O layer */
public interface IntakeHardware {
    public double getAppliedVolts();

    public double getSupplyCurrentAmps();

    public double getStatorCurrentAmps();

    public double getVelocityRpm();

    public double getTempCelsius();

    public void setVolts(double volts);

    public void setVelocity(double rpm);
}
```

> IntakeHardwareReal.java
```Java
/** An impl for real hardware*/
public class IntakeHardwareReal implements IntakeHardware {
    public IntakeHardwareReal() {
        ...
    }

    public double getAppliedVolts() {
        ...
    }

    public double getSupplyCurrentAmps() {
        ...
    }

    public double getStatorCurrentAmps() {
        ...
    }

    public double getVelocityRpm() {
        ...
    }

    public double getTempCelsius() {
        ...
    }

    public void setVolts(double volts) {
        ...
    }

    public void setVelocity(double rpm) {
        ...
    }
}
```

The `IntakeHardwareSim.java` will be similar to the real one with different logic within the methods.

> Intake.java
```Java
/** public interface to be used by the rest of the robot */
public class Intake extends SubsystemBase {
    public Intake() {
        ...
    }

    public Command runUntilCollect() {
        ...
    }

    public Command toss() {
        ...
    }
}
```

## Closing thoughts
In this section we've learned how we can seperate our subsystem into layers for both clarity and simulating logic without a real robot. However, if we were to implement this boilerplate logic everytime we created a new subsystem, it would end up being extremely tedious. See the [team-library reference](team-library) for one approach to reducing this repetition.

[Mechanism Examples](onboarding-b-ex) | [Reading: B.5](onboarding-b-5) | [Home Page](Home)
