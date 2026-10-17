# B.4: Reading — Units, Ratios & Conventions

A number is useful only when we know what it measures. A motor turning at 60 revolutions per second is not necessarily a flywheel turning at 60 revolutions per second.

## Quantities and units

Voltage, angle, angular velocity, distance, and linear velocity measure different things. RPM and revolutions per second are different units:

```text
revolutions per second = RPM / 60
radians = revolutions × 2π
```

Names such as `targetRpm` and `heightMeters` show the units of plain Java numbers. A units library can make the quantity part of the type.

## Ratio conventions

We'll use this convention:

```text
reduction = motor revolutions / mechanism revolutions
mechanism revolutions = motor revolutions / reduction
mechanism velocity = motor velocity / reduction
```

For a motor driving a 60-tooth gear through a 12-tooth gear:

```text
reduction = 60 / 12 = 5
10 motor revolutions = 2 mechanism revolutions
```

The total reduction is the product of the stage reductions. An external sensor may be on a different shaft from the motor, so its ratio is separate. Vendor fields such as rotor-to-sensor and sensor-to-mechanism describe specific relationships.

The [pivot example](pivot-example) has separate motor-to-encoder and encoder-to-mechanism stages. The shaft connections determine which way around each ratio belongs.

## Integer division

In Java, `60 / 18` uses integer arithmetic and produces `3`, even when assigned to a double. Floating-point operands keep the fractional part:

```java
double stageRatio = 60.0 / 18.0;
double toleranceRps = 500.0 / 60.0;
```

An incorrect ratio can affect feedback, setpoints, and limits at the same time.

## Rotation and distance

For a drum with an effective radius:

```text
cable travel = drum revolutions × 2π × drum radius
```

The rigging relationship then determines carriage travel. Drum radius and staging both affect the result. An angle unit does not become a distance unit simply because its numeric value looks reasonable.

## Positive directions and reference positions

A coordinate convention includes:

* The viewing direction used when describing clockwise/counterclockwise.
* Which mechanism motion is positive.
* The reference position and sensor offset.
* The minimum and maximum allowed position.

A convenient roller convention is positive for intake and negative for eject. A convenient elevator convention is positive upward. These are choices that hardware configuration and simulation must implement consistently.

In the pivot example, the invented targets are 90 degrees stowed, 45 degrees ejecting, and 0 degrees intaking. These define a training coordinate system, not measured robot calibration.

## Further reading

* [FRCSoftware: Operators](https://frcsoftware.org/learning-course/stage0/operators/) — review Java arithmetic.
* [WPILib: Java Units](https://docs.wpilib.org/en/latest/docs/software/basic-programming/java-units.html) — quantities and conversions in robot code.
* [FRCDesign: Mechanical Power Transmission](https://www.frcdesign.org/learning-course/stage1/1B/introduction/) — gearing and belts.

---

[Previous Page](onboarding-b-3) | [Next Page](onboarding-b-5) | [Home Page](Home)
