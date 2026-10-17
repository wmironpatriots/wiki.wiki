# B.8: Assignment — Intake & Piece Detection

## Read first

* [B.1: Robot Projects & OpModes](onboarding-b-1)
* [B.7: Controlling a Roller](onboarding-b-7)

You'll create the project yourself, then add the roller. No starter simulation download is needed.

## 1. Create the project

Work in the [training repository](https://github.com/wmironpatriots/wiki) on your username branch.

In the team's 2027 WPILib VS Code:

1. Open the command palette and select `WPILib: Create a new project`.
2. Choose a Java template with the **OpModeRobot** base.
3. Set the base folder to `onboarding-B` inside your `wiki` checkout, the project name to `mechanism-sim`, and the team number to `6423`.
4. Enable desktop support and create the project in its own folder.
5. Open `onboarding-B/mechanism-sim` in VS Code.

The [WPILib project creation guide](https://docs.wpilib.org/en/latest/docs/software/vscode-overview/creating-robot-program.html) has screenshots of the wizard.

Keep the generated package names and Gradle wrapper. The project belongs inside the repository you already cloned; don't create another Git repository or branch inside it.

After generating the project, copy `b8-roller.md` from `onboarding-B/submission-templates/` into the project's `docs/` folder. Fill it in as you test the assignment.

## 2. Build and start simulation

Run `WPILib: Build Robot Code`, then `WPILib: Simulate Robot Code` from the command palette. Confirm that the generated program starts before adding mechanism behavior.

If the build fails, fix that first. A missing dependency and a bug in roller logic are different problems.

## 3. Add the roller and its controls

Use the generated `Robot` as the owner of one roller object. Add a teleop OpMode that receives that robot object and handles intake/eject requests.

For this assignment, the roller can use a small simulated I/O class that stores the requested voltage and a manually changeable piece-sensor value. A physics model and a vendor motor library aren't required.

Provide controls for intake, eject, and piece presence, using simulated controller inputs or editable simulation values. Show the requests, piece state, and requested roller voltage in a live display or timestamped trace. The default simulation GUI won't invent these values for your Java class.

The OpMode's stop behavior must clear its output request when the robot is disabled. Keep shared mechanism state in `Robot`, so switching OpModes doesn't create a second roller.

## 4. Implement the behavior

Use one roller output, a simulated piece sensor, and intake/eject requests. Use named, configurable intake and eject voltage constants. For this assignment, holding means requesting zero volts.

| Scenario | Expected result |
|---|---|
| No request | Roller output is zero |
| Intake requested, no piece | Roller runs inward |
| Piece detected while intaking | Roller stops, even if intake remains requested |
| Eject requested, with or without a piece | Roller runs outward |
| Intake and eject requested together | Eject takes priority |
| Request canceled or robot disabled | Roller output becomes zero |

Use nonblocking behavior. Re-read the sensor while running; do not capture its value only when the action starts. A manual simulated sensor toggle is sufficient here; a full game-piece physics model is not required.

## Expected folder structure

This is the project at the end of B.8. Class names are a guide; keep the package names generated for your project. `<robot-package>` below means that package's folder path, not a folder to create literally.

```text
wiki/
  onboarding-B/
    mechanism-sim/                       Open this folder in WPILib VS Code
      .gitignore                         Generated project files
      .wpilib/
      build.gradle
      settings.gradle
      gradlew
      gradlew.bat
      gradle/
      vendordeps/                        If generated or needed by dependencies
      src/
        main/
          java/
            <robot-package>/
              Main.java                  Generated entry point
              Robot.java                 Owns the roller
              opmode/
                MechanismTeleop.java     Your controls and stop behavior
              subsystems/
                roller/
                  Roller.java
                  RollerIO.java
                  RollerIOSim.java       Voltage request and simulated piece sensor
          deploy/
        test/
          java/
      docs/
        b8-roller.md
        evidence/                        Small traces/screenshots, if included
```

Keep the other files created by WPILib too. Empty source/deploy folders don't need placeholder files. Generated `build/` and `.gradle/` folders stay out of Git. The only `.git/` directory belongs at the `wiki/` repository root.

## Submit your work

Commit and push to **your username branch**. Mark B.8 ready for review in your onboarding PR. Include:

* The complete generated WPILib project under `onboarding-B/mechanism-sim/`, including your roller and OpMode code. Include the Gradle wrapper and project configuration; leave out generated `build/` and `.gradle/` folders.
* `docs/b8-roller.md` inside the project, with the WPILib version, build/run instructions, control mappings, and results for every scenario above. Identify which class owns the roller and which OpMode controls it.
* A short recording or a small timestamped output trace showing the sensor changing during intake, followed by cancellation. Commit small text traces under `docs/evidence/`; link recordings in the PR.

## What I'll check

I should be able to open the project folder, build it, start simulation, select your teleop OpMode, and reproduce every row without editing source code. Output direction is consistent with the documented convention, intake responds to a changing sensor, and no action leaves the roller running after cancellation.

---

[Previous Page](onboarding-b-7) | [Next Page](onboarding-b-9) | [Home Page](Home)
