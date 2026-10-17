# C.1: Reading — Feeding & Shooting

The intake, feeder, and flywheel have separate jobs. A shooting sequence coordinates them.

The intake collects a piece. The flywheel controls its speed and reports readiness. The feeder moves the piece into the flywheel. A shoot request brings those actions together.

## A shooting sequence

| State | What happens |
|---|---|
| No piece | A shoot request is rejected |
| Waiting for speed | The flywheel spins up; the feeder stays stopped |
| Feeding | A piece is present and the flywheel is ready, so the feeder runs |
| Piece has left | The feed action finishes |
| Canceled or faulted | The action ends and its output requests stop |

Each state is checked over repeated robot updates. Waiting for readiness inside a blocking loop would prevent the rest of the robot from updating.

## Readiness can change

Readiness matters throughout feeding. A target change, invalid measurement, or speed drop can make a ready flywheel become unready.

When that happens, the feeder stops. The sequence can wait for readiness again while the feed attempt is still within its timeout.

A piece sensor staying blocked does not prove that a piece is moving. A jammed feeder can leave the sensor unchanged, which is why a feed attempt also needs a timeout.

## Responsibility

The flywheel reports readiness. The sequence decides when feeding is allowed. Keeping those jobs separate lets the same flywheel code work for different shooting actions.

---

[Previous Page](onboarding-c) | [Next Page](onboarding-c-2) | [Home Page](Home)

