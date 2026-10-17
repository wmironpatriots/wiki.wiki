# C.4: Assignment — Integrated Shooting & Debugging

## Read first

* [C.1: Feeding & Shooting](onboarding-c-1)
* [C.2: Operator Controls & Cancellation](onboarding-c-2)
* [C.3: Fault Handling & Recovery](onboarding-c-3)

Continue with the roller and flywheel project from B. Add the feeder and shooting sequence below.

## Required implementation

* Coordinate intake, eject, shoot, and cancel using the priority rules in C.2.
* Feed only when a piece is available and the flywheel reports ready.
* Stop feeding when the piece leaves, readiness is lost, the action is canceled, or the robot is disabled.
* Reject a shoot request with no piece. End a feed attempt with a visible fault if the piece sensor never clears within 2 seconds. Start the feed timer when feeding first begins; readiness drops must not reset it.
* Put hardware access behind I/O interfaces. The simulator and a fake implementation must use the same mechanism behavior; do not copy that behavior into a separate test program.
* Provide repeatable fake-I/O scenarios for a flywheel that cannot reach its target and a piece sensor that stays blocked.
* Log requests, targets, measurements, piece state, readiness, feeder output, and fault transitions.

Physical hardware and a real-device I/O implementation are not required for this assignment.

## Expected folder structure

Keep working in the same project. Here's one way to organize the completed code; the class names are a guide. All generated project files from B remain in place.

```text
wiki/
  onboarding-B/
    mechanism-sim/
      src/main/java/<robot-package>/
        Main.java
        Robot.java                       Owns the shared mechanisms
        opmode/
          MechanismTeleop.java           Operator requests
        sequences/
          ShootingSequence.java          Coordinates the mechanisms
        subsystems/
          roller/
            Roller.java
            RollerIO.java
            RollerIOSim.java
            RollerIOFake.java            Stuck piece-sensor scenario
          flywheel/
            Flywheel.java
            FlywheelIO.java
            FlywheelIOSim.java
            FlywheelIOFake.java          Unreachable-speed scenario
          feeder/
            Feeder.java
            FeederIO.java
            FeederIOSim.java
      docs/
        b8-roller.md
        b10-flywheel.md
        c4-integration.md
        c4-debugging.md
        evidence/                        Normal, failing, and fixed traces
```

The fake implementations plug into the same mechanism code as the simulator. The shooting behavior belongs in one place; the fake scenarios shouldn't contain another copy of it. Recordings can be linked in the PR.

## Submit your work

Copy `c4-integration.md` and `c4-debugging.md` from `onboarding-B/submission-templates/` into the project's `docs/` folder. Fill them in with your results and bug report.

Commit and push to **your username branch**. Mark C.4 ready for review in your onboarding PR. Include:

* The integrated implementation and the fake-I/O scenarios.
* `docs/c4-integration.md` inside the project with commands/controls to run the normal sequence, both fault scenarios, and cancellation during spin-up and feeding. Also show eject interrupting a shot, conflicting requests, and disable during feeding.
* Small traces or linked recordings showing a successful shot, each timeout, and cancellation.
* `docs/c4-debugging.md` documenting one actual implementation defect you found and fixed: reproduction steps, expected/observed behavior, the log evidence, the cause, and the change that fixed it. Preserve the failing trace and identify the fix commit.

An intentionally introduced defect is acceptable if no suitable bug occurred during development. A triggered fault is not automatically a code defect: the report must show incorrect program behavior and its correction, such as a readiness timer that failed to reset.

## What I'll check

I should be able to run the normal and fault scenarios from the documentation. Feeding never starts before readiness, both timeouts prevent continued action, and cancellation stops commanded outputs. The debugging report connects a visible failure to a code change and shows the same scenario passing afterward.

Ask another member to try your program before review. If they need you to explain how to run it, add the missing steps to your notes.

---

[Previous Page](onboarding-c-3) | [Next Page](onboarding-d) | [Home Page](Home)

