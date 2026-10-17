# B.7: Reading — Controlling a Roller

A roller is a useful first mechanism because we can develop meaningful behavior with a motor output and a piece sensor.

## The mechanism

![Pivoting intake](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-5-1.png)

Our example uses the rollers of FRC 1778's 2024 pivoting intake. The pivot and rollers perform different motions. Here we control only the rollers.

![Roller hardware](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-5-2.png)

The mechanism uses one motor to drive several rollers. The example substitutes Kraken hardware for the NEO; the two use different motor configurations.

![Roller transmission](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-5-3.png)

The belts and gears determine how motor direction relates to roller motion. An open belt typically preserves rotation direction when viewed consistently; meshing external gears reverse it. The surface motion where the rollers touch a piece determines whether it moves inward or outward.

![Roller direction](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-5-4.png)

## Roller actions

| Action | Requested roller output | Completion or stop condition |
|---|---|---|
| Intake | Positive, chosen for collection | Piece detected, canceled, or timeout |
| Hold | Zero or a separately validated holding output | New request |
| Eject | Negative, chosen for ejection | Operator releases, canceled, or defined completion |

The voltages are tuning values, not percentages. A request for 0.1 volts is very different from a 10 percent output request. A name that includes the unit makes this distinction clear.

![Collecting a piece](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-5-5.png)

During collection, the whole-robot sequence may deploy the pivot and drive toward a piece. The roller's responsibility is to transport the piece and report the relevant sensor state.

![Ejecting a piece](https://raw.githubusercontent.com/wiki/wmironpatriots/wiki/onboarding-pages/onboarding-b-5-6.png)

Likewise, the pivot's eject angle and the roller's reverse output are separate responsibilities coordinated by another action.

## Interruption and cancellation

The robot reads sensors and updates outputs repeatedly. A blocking loop that waits for a sensor prevents other robot code from updating.

A command has behavior while it runs and when it finishes or is interrupted. The motor's last output request may remain active after a command ends, so stopping the action also needs defined output behavior.

If intake and eject are requested together, an ownership rule determines which action controls the motor. Two independent output writers can otherwise overwrite each other's requests.

## Multiple motors

Mechanically coupled motors should cooperate on the same output. Follower direction depends on the mechanism, and devices on a shared bus need distinct IDs.

Separate roller stages that need independent speeds or directions should remain independently controllable. "Several motors" does not automatically mean "one leader and followers."

## Further reading

* [FRCSoftware: Command-Based Concepts](https://frcsoftware.org/learning-course/stage1/stage1b/command-based-overview/) — actions and ownership.
* [Detailed roller example](roller-example) — CAD/reveal links, motor configuration, team-library code, and follower example.

---

[Previous Page](onboarding-b-6) | [Next Page](onboarding-b-8) | [Home Page](Home)
