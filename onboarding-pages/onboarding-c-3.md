# C.3: Reading — Fault Handling & Recovery

A sequence cannot assume that every requested action will succeed. A flywheel can fail to reach speed, and a piece can stay in the feeder.

## Timeouts

The project uses two timeouts:

| Condition | Timeout | Result |
|---|---|---|
| Flywheel cannot become ready | 3 seconds | Spin-up fails and the flywheel output request stops |
| Piece sensor does not clear during a feed attempt | 2 seconds | Feeding fails and the feeder stops |

The feed timer starts when the feeder first runs. A later readiness drop doesn't restart that timer; otherwise the attempt could continue indefinitely.

A completed action and a timed-out action are different results. A timeout should leave a visible fault so the operator and logs can explain why the sequence ended.

## Retrying

A fault stays visible until the request is released and retried. A new attempt starts with fresh timers. Holding a button should not repeatedly restart a failed action.

Cancellation and disable also end the action. They are normal stop conditions, not evidence of a mechanism fault.

## Faults and bugs

A stuck sensor is a simulated fault. Code that keeps feeding after its timeout has a bug.

For the debugging assignment, useful evidence shows what happened, why the program made that decision, and how a code change corrected it. A trace before and after the fix makes the difference visible.

---

[Previous Page](onboarding-c-2) | [Next Page](onboarding-c-4) | [Home Page](Home)

