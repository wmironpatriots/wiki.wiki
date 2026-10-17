# C.2: Reading — Operator Controls & Cancellation

Several buttons can be pressed at once. Without a shared rule, intake, eject, and shoot can fight over the same outputs.

## Request priority

For this project, the priority is:

| Priority | Request | Result |
|---|---|---|
| Highest | Disabled or cancel | Active actions stop |
| 2 | Eject | Shooting ends and the rollers run outward |
| 3 | Shoot | The shooting sequence controls the feeder and flywheel |
| Lowest | Intake | The rollers collect a piece |

Only one action controls a given output at a time. For example, holding intake while shooting doesn't give the intake action permission to overwrite the shooting sequence's output.

## Ending an action

A command ending doesn't necessarily clear the motor's last request. Its completion and interruption behavior determine what happens next.

In this project, canceling shooting stops the feeder and requests zero flywheel output. The simulated flywheel can coast down. Ejecting also ends the shot, so releasing eject does not resume a half-finished shot.

A new shooting attempt starts with a fresh request after the previous request has been released.

## Controls and status

Controls are easier to test when their meanings are consistent. The simulation's status display can distinguish waiting for speed, feeding, complete, canceled, and faulted. That makes it possible to tell whether the robot rejected a request or accepted it and is still waiting.

---

[Previous Page](onboarding-c-1) | [Next Page](onboarding-c-3) | [Home Page](Home)

