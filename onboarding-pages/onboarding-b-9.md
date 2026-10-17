# B.9: Reading — Feedback & Flywheel Readiness

A shooter needs to reach a suitable measured speed before another mechanism feeds a piece. Requesting a speed and reaching that speed are different events.

## The mechanism

![Flywheel shooter](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-6-1.png)

The example models FRC 1678's 2022 flywheel shooter. Two motors drive a shared transmission.

![Flywheel transmission](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-6-2.png)

The example identifies equal-tooth-count pulleys, giving a 1:1 speed relationship along those belt stages. Other gears can change the direction of the hood rollers. The complete transmission determines whether motor speed equals the controlled mechanism speed.

A flywheel stores rotational energy. Contact with a game piece removes some of that energy, so its speed can drop during a shot.

## Open-loop and closed-loop control

An open-loop request supplies an output such as voltage without correcting it from the measured speed. That can be sufficient for a roller, but the resulting velocity changes with load and available voltage.

Closed-loop control compares a target with a measurement:

```text
error = target velocity - measured velocity
```

A proportional feedback term requests more correction for a larger error. Integral and derivative terms add other kinds of correction, but increasing every gain is not a tuning strategy.

A feedforward model estimates the output required for the intended motion. For a simple flywheel, this can include friction, velocity, and acceleration terms. Feedback then corrects differences between the model and actual behavior.

See [WPILib's PID introduction](https://docs.wpilib.org/en/latest/docs/software/advanced-controls/introduction/introduction-to-pid.html) and [feedforward introduction](https://docs.wpilib.org/en/latest/docs/software/advanced-controls/introduction/introduction-to-feedforward.html) for the equations and tuning background.

The loop may run in the motor controller or in robot code. Two independent loops controlling the same quantity can interfere with each other.

## Readiness

A basic speed check is:

```java
boolean withinTolerance =
    Math.abs(targetRpm - measuredRpm) <= toleranceRpm;
```

This is a calculation fragment, not a complete robot command. Its inputs must use the same units.

The training example uses a tolerance of 500 RPM. That illustrates a configurable error band; the actual acceptable error depends on the shooter and desired shot.

A reliable shooting decision also needs context:

* Shooting has been requested and the target is a valid shooting speed.
* The velocity measurement is valid.
* The speed has stayed within tolerance for a specified duration.
* The feeder is allowed to run.

Without the first condition, a stopped flywheel at a zero target could appear "ready." Without a dwell time, briefly crossing the target could release a piece too early.

A target change, invalid measurement, or speed outside the permitted band resets the readiness timer.

## Speed during a shot

A shot can lower flywheel speed. Target velocity, measured velocity, applied output, error, and readiness show the drop and recovery over time.

The flywheel owns speed control and reports readiness. The shooting sequence owns when to feed, how long to wait, and what to do if readiness never arrives.

## Further reading

* [FRCSoftware: Control & Telemetry Overview](https://frcsoftware.org/learning-course/stage1/stage1c/stage-overview/) — context for control and measurement.
* [Detailed flywheel example](flywheel-example) — mechanical analysis, motor configuration, and team-library implementation.

---

[Previous Page](onboarding-b-8) | [Next Page](onboarding-b-10) | [Home Page](Home)
