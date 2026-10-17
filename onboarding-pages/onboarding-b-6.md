# B.6: Reading — Logging & Mechanism Debugging

A mechanism that behaves incorrectly gives us a question to investigate. Logs let us compare what the code requested with what the mechanism measured.

## Useful signals

These signals help explain what a mechanism is doing:

| Signal | What it helps explain |
|---|---|
| Requested action | What the operator or sequence asked for |
| Target and measured position/velocity | Whether the mechanism followed the request |
| Applied output | What effort the controller actually produced |
| Raw and interpreted sensors | Whether polarity or filtering changed the meaning |
| Ready, homed, and fault state | Why the next step was permitted or blocked |
| Action start, finish, and interruption | Why behavior changed at a particular time |

Signal names include units, and related signals belong together. Timestamped data makes it possible to compare events that happened at the same time.

Telemetry is how we expose live values or record them for later inspection. The exact dashboard and logging API belong to the project's selected toolchain. See [WPILib's telemetry guide](https://docs.wpilib.org/en/latest/docs/software/telemetry/telemetry.html).

## Debugging a mechanism

A useful investigation starts with a repeatable failure. The inputs show what was requested, the target shows what the mechanism tried to do, and the output and measurement show what actually happened.

A change is easier to assess when the same scenario runs before and after it. Changing several settings at once makes it harder to tell which one mattered.

A wrong ratio, direction, or sensor reading can look like a tuning problem. Changing gains won't fix the underlying measurement.

## Common patterns

| Observation | First things to investigate |
|---|---|
| Position changes by a consistent wrong scale | Units and gear/sensor ratios |
| Measurement moves away from the target | Output direction and measurement sign |
| Feeder waits forever | Readiness conditions, sensor state, timeout behavior |
| Readiness flashes briefly | Dwell-time logic and actual velocity response |
| A motor keeps running after cancellation | Cleanup behavior and other output writers |
| Simulation moves instantly to every target | Whether the model represents dynamics |

The signals help distinguish these possibilities.

## Reading a graph

A graph of target and measurement shows how well the mechanism follows the request. Output and state transitions help explain the response. A graph can show that the target was never set, the output saturated, the sensor was inverted, or the action ended early.

A flywheel graph can show the feed event, speed drop, and recovery. For a position mechanism, both position and velocity matter when deciding whether a move has finished.

## Further reading

* [FRCSoftware: Debugging](https://frcsoftware.org/learning-course/stage0/debugging/) — compiler errors, runtime problems, and debugging tools.
* [FRCSoftware: Control & Telemetry Overview](https://frcsoftware.org/learning-course/stage1/stage1c/stage-overview/) — why measurements matter.

---

[Previous Page](onboarding-b-5) | [Next Page](onboarding-b-7) | [Home Page](Home)
