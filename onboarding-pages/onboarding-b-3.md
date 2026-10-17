# B.3: Reading — Hardware, Sensors & Calibration

Software controls physical hardware by sending outputs and reading inputs. Each signal has a meaning that depends on the hardware and wiring.

## Motors and motor controllers

![Motor hardware](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-2-1.png)

A motor converts electrical energy into motion. Its motor controller handles electrical switching and may also run a control loop using sensor feedback. Some products combine the motor, controller, and sensors in one assembly; others use separate devices.

Our examples use Kraken x44/x60 motors and also discuss NEO/Spark hardware. Different motors and controllers need different configurations. A small hobby servo and an FRC brushless motor/controller assembly are different kinds of hardware.

The robot's hardware map lists each device's bus or port, ID, wiring, and purpose. IDs and current limits in an example are not settings for every mechanism.

## Digital sensors

### Limit switches

![Limit switch](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-2-2.png)

A limit switch changes an electrical signal when actuated. It can identify a homing position or detect contact with a game piece.

A raw value of true doesn't always mean "pressed." Wiring and normally open/normally closed contacts affect the reading. A name such as `isHomeSwitchPressed` describes the interpreted state after accounting for polarity.

### Beam-break sensors

![Beam-break sensor](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-2-3.png)

A beam-break uses an emitter and receiver. A passing piece interrupts the beam. As with a switch, electrical polarity determines how the raw signal becomes `hasPiece`.

Sensors can briefly change as a piece vibrates or passes an edge. Debouncing requires a signal to remain in a state for a chosen duration before accepting that change. Too much filtering can miss a fast-moving piece, so the useful duration depends on the behavior.

## Encoders

![Encoder](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-2-4.png)

An encoder measures rotation. We can use that measurement to calculate motor velocity, arm angle, or elevator displacement.

A relative encoder tracks changes from a reference. Its reading alone generally does not establish where a mechanism is after startup. The program must restore or establish a meaningful zero.

An absolute encoder reports a position within its measurement range without first moving to a home switch. A single-turn encoder repeats once per revolution. Its offset, direction, mounting ratio, and wraparound affect the reported mechanism position.

An absolute encoder can be useful on an elevator, but a single-turn reading on a shaft that turns many times does not uniquely identify the elevator's height. Whether it provides enough information depends on placement, gearing, range, and startup strategy.

See [WPILib's encoder documentation](https://docs.wpilib.org/en/latest/docs/software/hardware-apis/sensors/encoders-software.html) for additional measurement and calibration details.

## Establishing zero

Homing moves a mechanism toward a known reference, detects it, and assigns a known position. A complete homing procedure also defines the direction, output, timeout, and behavior if the reference never appears.

A software limit depends on a trustworthy position measurement. If zero is wrong, a software limit can be wrong too. Physical testing must verify calibration and limits before unrestricted movement.

## Further reading

* [FRCSoftware: Additional Motors](https://frcsoftware.org/learning-course/stage1/stage1a/kitbot-additional-motors/) — another motor-control example.
* [B.4: Units, Ratios & Conventions](onboarding-b-4) — turn raw rotation into mechanism measurements.

---

[Previous Page](onboarding-b-2) | [Next Page](onboarding-b-4) | [Home Page](Home)
