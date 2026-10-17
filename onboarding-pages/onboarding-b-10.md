# B.10: Assignment — Flywheel Control & Readiness

## Read first

* [B.9: Feedback & Flywheel Readiness](onboarding-b-9)

Keep working in `onboarding-B/mechanism-sim/`, the project you created in B.8. Add a simulated flywheel whose measured speed changes over time. Setting a target should not instantly set its speed.

## Required behavior

For this simulation assignment, use a shooting target of 3000 RPM, a tolerance of 100 RPM, and a readiness dwell time of 0.2 seconds. Keep these as named constants. They are exercise values, not hardware tuning recommendations.

* On a spin request, control the flywheel toward the target.
* Report ready only while shooting is requested, the measurement is valid, and velocity has remained within tolerance for the entire dwell time.
* Clear readiness when the target changes, speed leaves tolerance, the request is canceled, or the measurement becomes invalid.
* On cancellation or disable, request zero output and clear readiness. Simulated speed may coast down.
* Provide a simulation control that drops measured speed below the readiness band to represent a shot or load disturbance.
* Allow me to change the target and toggle measurement validity through documented simulation controls, without editing source code.
* Provide a simulation control that prevents reaching the target. If the spin request cannot become ready within 3 seconds, latch a timeout fault, request zero output, and keep readiness false until the request is released and retried.

Add a flywheel physics model or a documented simple dynamic model. Show where the speed controller runs and how `simulationPeriodic()` advances the model. This extends your project; there isn't a separate simulation to download.

## Expected folder structure

Extend the B.8 project. This tree shows the source and submission files; the Gradle wrapper and other project files remain in place.

```text
wiki/
  onboarding-B/
    mechanism-sim/
      src/main/java/<robot-package>/
        Main.java
        Robot.java                       Now owns the roller and flywheel
        opmode/
          MechanismTeleop.java           Includes flywheel simulation controls
        subsystems/
          roller/
            Roller.java
            RollerIO.java
            RollerIOSim.java
          flywheel/
            Flywheel.java
            FlywheelIO.java
            FlywheelIOSim.java           Includes the changing-speed model
      docs/
        b8-roller.md
        b10-flywheel.md
        evidence/                        Graphs/traces, if stored in the repo
```

These class names are a guide. A separate physics-model class is fine too; its update still needs to be connected to the robot's simulation loop. Linked recordings can go in the onboarding PR instead of this folder.

## Submit your work

Copy `b10-flywheel.md` from `onboarding-B/submission-templates/` into the project's `docs/` folder, then fill in your run instructions and results.

Commit and push to **your username branch**. Mark B.10 ready for review in your onboarding PR. Include the code and `docs/b10-flywheel.md` inside the project with instructions and results for:

| Scenario | Evidence required |
|---|---|
| Startup at zero target | Readiness remains false |
| Normal spin-up | Speed approaches the target; readiness waits for the dwell time |
| Simulated shot | Speed drops; readiness clears and later recovers |
| Target change | Readiness clears and is reevaluated |
| Invalid measurement | Readiness remains false until a valid measurement satisfies the full dwell time |
| Unreachable target | Timeout fault appears and output becomes zero |
| Cancel and retry | Request clears the fault as specified and a new spin-up can begin |

Attach a graph of target RPM, measured RPM, and readiness over time, plus the timeout trace. Use small screenshots or CSV excerpts under `docs/evidence/`, or link a recording in the PR.

## What I'll check

I should be able to reproduce the scenarios using documented controls. Readiness comes from measured behavior, and the graph shows that the dwell, reset, disturbance, and timeout rules actually run.

---

[Previous Page](onboarding-b-9) | [Next Page](onboarding-b-11) | [Home Page](Home)
