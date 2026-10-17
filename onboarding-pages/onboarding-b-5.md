# B.5: Reading — Real & Simulated I/O

The mechanism behavior should not need to know whether its measurements came from a real motor or a simulator. An I/O boundary lets us change that source while keeping the behavior.

## Responsibilities

![Hardware and public interfaces](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-3-1.png)

There are three useful responsibilities:

| Responsibility | Example |
|---|---|
| Hardware access | Read motor velocity; send an output request |
| Mechanism behavior | Track the target; report piece detection or readiness |
| Coordination | Wait for readiness, then feed a piece |

The hardware boundary is the I/O layer. The actions available to the rest of the robot form the public interface.

![Real and simulated implementations](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-3-2.png)

Both real and simulated I/O implement the same contract: units, direction, meaning, and update behavior.

## A small I/O contract

This plain Java interface is an example, not a required team-library API:

```java
public interface RollerIO {
    double getVelocityRpm();

    boolean hasPiece();

    void setVoltage(double volts);
}
```

A real implementation reads hardware and sends motor requests. A physics simulation computes a changing velocity from its model and returns a simulated sensor value. A fake lets a test or operator supply selected inputs and inspect requested outputs without modeling physics.

The extended interface also exposes applied voltage, supply current, stator current, temperature, and a velocity-control request. Those measurements help with control and diagnosis. An interface need not contain every feature of a vendor API.

## Control ownership

If I/O accepts a voltage request, the mechanism layer may calculate that voltage using its controller. If I/O accepts a velocity request, it may delegate velocity control to the motor controller.

Both approaches can work. The real and simulated implementations need to agree on what each request means. A simulated velocity request should not silently turn into an immediate measured velocity unless that simplification is intentional.

## Simulation updates

A simulation needs an update path:

1. The I/O implementation receives an output request.
2. The physical model advances by the elapsed time.
3. The updated measurements become available.
4. The robot behavior reacts on its next update.

Update order and time step affect the simulation's behavior. A fake can test sequencing; a physics model helps explore control response. Neither proves wiring, polarity, calibration, friction, or current behavior on the real robot.

See [WPILib's physics simulation guide](https://docs.wpilib.org/en/latest/docs/software/wpilib-tools/robot-simulation/physics-sim.html) for model integration.

## The team library

Our library handles repeated work through `ServoIO`, its real/simulated implementations, and bases such as `MotorSubsystem`, `ServoSubsystem`, and `FlywheelSubsystem`.

![Team-library hierarchy](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-4-2.png)

The [team-library reference](team-library) shows the class hierarchy and constructors. The base classes handle input updates, output requests, targets, readiness, and cancellation.

## Further reading

* [FRCSoftware: Interfaces, Generics, and Lists](https://frcsoftware.org/learning-course/stage0/interfaces-lists/) — Java interface background.
* [FRCSoftware: Drivetrain Simulation](https://frcsoftware.org/learning-course/stage1/stage1a/drivetrain-sim/) — another simulation example.
* [Extended I/O example](io-architecture-reference) — interface and class sketches.

---

[Previous Page](onboarding-b-4) | [Next Page](onboarding-b-6) | [Home Page](Home)
