# B.2: Reading — Understanding a Mechanism

Let's split the robot into smaller parts. A mechanism is a physical assembly that does something, such as collecting a piece or rotating an arm. A subsystem is how our software groups related hardware and exposes useful actions.

## Mechanism behavior

Consider a pivoting intake. It can rotate outward, run its rollers, detect a piece, and return to its stowed position. Those actions involve two independently controlled motions: the pivot and the rollers.

We may give those motions separate software ownership so that one action can rotate the pivot while another runs the rollers. The important question is which actions should be allowed to control each output at the same time. Splitting classes alone does not solve coordination; commands must declare ownership consistently.

A useful description of the intake is:

| Part | Output | Input | Requested action |
|---|---|---|---|
| Rollers | Motor voltage | Piece sensor, motor velocity | Intake, hold, eject |
| Pivot | Motor output | Pivot angle | Stow, deploy, move to eject angle |

The physical mechanism, the subsystem class, and the commands using it are three different parts of the design.

## Four common mechanism patterns

### Rollers

![Roller intake](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-1-1.png)

Rollers move game pieces through contact with rotating wheels. Many can start with simple voltage control and sensor-based stopping. Different roller stages may need independent control even if they share one physical intake.

### Flywheel shooters

![Flywheel shooter](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-1-2.gif)

A flywheel shooter stores rotational energy and transfers some of it to a game piece. Its software commonly controls wheel velocity and reports whether the measured speed is suitable for feeding.

### Pivots

![Pivot mechanism](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-1-3.gif)

A pivot, often called an arm, rotates around a shaft. Its software usually controls angle within a limited range and accounts for gravity.

### Elevators

![Elevator mechanism](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-1-4.gif)

An elevator moves a carriage or another mechanism along a linear path.

![Elevator staging](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-1-5.gif)

Continuous and cascade rigging produce different relationships between drum movement and carriage movement. In a typical cascade arrangement, each moving stage extends relative to the stage below it, so the final carriage moves farther than one stage alone. The rigging determines how motor rotations translate into carriage height.

These are recurring patterns, not an exhaustive list of robot subsystems.

## State and requests

A request describes what we want: "run at this speed" or "move to this angle." Measured state describes what is happening. Requested speed is not evidence that the flywheel reached that speed.

Other code should be able to ask useful questions such as "is a piece present?" or "is the pivot at its target?" without knowing motor IDs or vendor configuration details.

## Further reading

* [FRCSoftware: Command-Based Concepts](https://frcsoftware.org/learning-course/stage1/stage1b/command-based-overview/) — another explanation of actions and shared mechanism ownership.
* [FRCDesign: Shooter](https://www.frcdesign.org/learning-course/stage2/2A/introduction/) and [Elevator](https://www.frcdesign.org/learning-course/stage2/2D/introduction/) — mechanical background.

---

[Previous Page](onboarding-b-1) | [Next Page](onboarding-b-3) | [Home Page](Home)
