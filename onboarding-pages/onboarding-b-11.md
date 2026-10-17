# B.11: Reading — Position-Controlled Mechanisms

A pivot and an elevator both move to positions, but their coordinates, gravity loads, and calibration differ.

## Pivots

![Two-pivot robot](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-7-1.png)

The example shows FRC 971's 2023 robot with two pivoting joints. Each joint has its own position, while coordinated motion must also account for the relationship between them.

Our detailed training implementation uses FRC 1778's pivot intake:

![Pivot transmission](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-7-2.png)

![Pivot sensor](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-7-4.png)

![Pivot gearing](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-7-3.png)

An encoder away from the pivot shaft measures a related rotation, not necessarily the pivot angle itself. Its ratio and offset convert that reading into the mechanism's coordinate system.

The simulation uses these invented targets:

| Action | Target angle |
|---|---|
| Stowed | 90 degrees |
| Ejecting | 45 degrees |
| Intaking | 0 degrees |

Its example tolerance is 2.5 degrees. These values describe the exercise; use measured calibration and mechanically valid travel for a real robot.

## Elevators

An elevator uses a linear coordinate, such as carriage height in meters. Gearing, drum circumference, and the rigging relationship determine how motor rotations become carriage height.

The reported height depends on an established reference. A typical homing sequence moves toward a known switch, stops when it activates, and assigns the corresponding position. It must also stop with a fault if the switch is never reached within the permitted time.

Before homing, the program needs a defined set of permitted requests and a way to retry calibration.

## Holding against gravity

Reaching a target is not the same as staying there. Removing output may allow a loaded mechanism to move.

A gravity feedforward estimates the output needed to support the load. A simple vertical elevator has an approximately constant gravity load; a pivot's load changes with its angle and mass distribution. The chosen angle reference affects the gravity calculation.

Feedback corrects position error; friction and intended motion also affect the required output. A motor-controller brake setting is not equivalent to actively holding a commanded position.

## Motion profiles

A step change in target asks for a new final position immediately. A motion profile generates intermediate position and velocity references under chosen motion constraints.

The controller tracks those references. Profiling does not establish zero, enforce every collision constraint, or guarantee that the mechanism can follow an overly aggressive request. See [WPILib's motion profile documentation](https://docs.wpilib.org/en/latest/docs/software/advanced-controls/controllers/trapezoidal-profiles.html).

## Limits and completion

The mechanism has a valid travel range and a defined response to requests outside it. Software limits depend on correctly scaled and calibrated measurements.

For a coordinated action, being near the target may not be enough if the mechanism is still moving quickly. Completion can depend on position tolerance, velocity, and settling time needed for the next action.

On interruption, the mechanism may hold its current position, move to a defined state, or stop, depending on its requirements.

## Further reading

* [FRCSoftware: Control & Telemetry Overview](https://frcsoftware.org/learning-course/stage1/stage1c/stage-overview/) — control concepts to revisit.
* [Detailed pivot example](pivot-example) — CAD, ratios, targets, and configuration.
* [Elevator example](elevator-example) — implementation still to be written.

---

[Previous Page](onboarding-b-10) | [Next Page](onboarding-c) | [Home Page](Home)
