# B.1: Reading — Robot Projects & OpModes

Before writing a subsystem, let's look at the program it belongs to. A robot project has build files, an entry point, a shared robot object, and code for the selected operating mode.

This is reading. The project creation and code to submit are in [B.8](onboarding-b-8).

## Where your code goes

Keep your assignment code in the [training repository](https://github.com/wmironpatriots/wiki), on your username branch.

For B.8, you'll create the robot project at `onboarding-B/mechanism-sim/`. B.10 and C will extend that same project.

## Creating a project

WPILib VS Code has a project creator: `WPILib: Create a new project`. For this assignment, the choices are a Java template based on **OpModeRobot**, team 6423, with desktop support enabled.

The installed WPILib version determines the generated dependencies. These readings use the 2027 OpMode framework, so the project needs the team's 2027 WPILib installation.

The project creator supplies the Gradle files and initial Java classes. The [WPILib project creation guide](https://docs.wpilib.org/en/latest/docs/software/vscode-overview/creating-robot-program.html) shows the screens.

## What the folders mean

Here's the shape of our project. The Java package path depends on what the project creator generates; `org/frc6423/robot` is an example.

```text
wiki/                              Git repository; your username branch
  onboarding-A/                    Java assignments
  onboarding-B/
    mechanism-sim/                 WPILib project; open this folder in VS Code
      build.gradle
      settings.gradle
      gradlew
      gradlew.bat
      gradle/
      .wpilib/
      vendordeps/
      src/
        main/
          java/
            org/frc6423/robot/
              Main.java
              Robot.java
              opmode/
                MyTeleop.java
                MyAuto.java
              subsystems/          Added as we write mechanism code
          deploy/
        test/
          java/
      build/                       Generated build output
```

The generated template may use different example names. A package declaration and its folder path need to agree: `package org.frc6423.robot.opmode;` belongs under `org/frc6423/robot/opmode/`.

| File or folder | Purpose |
|---|---|
| `build.gradle` | Plugins, dependencies, build settings, and desktop/deployment configuration |
| `settings.gradle` | Gradle project and plugin configuration |
| `gradlew`, `gradlew.bat`, `gradle/` | The Gradle wrapper used to build this project |
| `.wpilib/` | WPILib project settings, including the team number |
| `vendordeps/` | Dependency descriptions for libraries installed through WPILib's vendor tools |
| `src/main/java/` | Program source |
| `src/main/deploy/` | Static files that can be deployed with the program |
| `src/test/java/` | Test source |
| `build/`, `.gradle/` | Generated output and caches; not assignment source |

The project folder and repository root are different levels. VS Code needs the folder containing `build.gradle`; Git still tracks it as part of the parent `wiki` repository.

## Where the program starts

`Main.java` is the Java entry point. It starts WPILib with our `Robot` class. Startup then creates the shared robot objects and enters WPILib's update loop.

```text
Main.main()
  -> WPILib starts Robot
     -> Robot creates shared mechanisms and controls
     -> an OpMode is selected
        -> the selected behavior runs while enabled
```

`Robot` extends `OpModeRobot`. It owns objects that should last across mode changes, such as the roller, flywheel, and their I/O implementations.

An OpMode receives that shared `Robot` through its constructor. If every OpMode created a new roller object instead, each could end up with a separate target or hardware connection.

The [project structure guide](https://docs.wpilib.org/en/latest/docs/software/commandbased/commands-v3/structuring-your-project.html) explains how shared mechanisms, OpModes, and commands fit together.

## What is an OpMode?

An OpMode is a selectable behavior for autonomous, teleop, or utility operation. In Java, the class extends `PeriodicOpMode` and uses an annotation such as `@Teleop`, `@Autonomous`, or `@Utility`.

The framework discovers annotated classes in the robot package and its subpackages. That's why a class in the wrong package may not appear in the mode selector.

The main callbacks are:

| Callback | When it runs |
|---|---|
| Constructor | When the selected OpMode instance is created |
| `disabledPeriodic()` | Repeatedly while that OpMode is selected and disabled |
| `start()` | When the OpMode is enabled |
| `periodic()` | Repeatedly while enabled |
| `end()` | When an enabled OpMode ends |
| `close()` | When the instance is disposed |

A constructor isn't a place to wait for a button or spin a motor. It can run before the robot is enabled. The framework also creates fresh OpMode instances as the lifecycle changes, so a constructor isn't a one-time initialization point for the whole robot.

[WPILib's OpMode documentation](https://docs.wpilib.org/en/latest/docs/software/basic-programming/opmodes.html) describes selection and the lifecycle in detail.

## Robot updates and OpMode updates

`Robot.robotPeriodic()` runs across modes, including while disabled. An OpMode's `periodic()` belongs to that mode's enabled behavior. They are separate callbacks.

In a command-based project, the scheduler also needs its regular update. An OpMode chooses or binds behavior; commands handle the actions, and mechanisms own their state. The template's existing scheduler call must not be duplicated in each OpMode.

Simulation has another callback, `simulationPeriodic()`, for advancing simulated hardware. Starting simulation alone doesn't create a physical model of a motor.

## Building and running

The first build compiles the project and resolves its dependencies. It doesn't move a robot.

`WPILib: Simulate Robot Code` runs the program on your computer. Desktop support supplies the native libraries needed for this. The simulation controls provide robot mode and enable/disable state; the program still has to implement sensor values, motor models, and displays.

The plain Java Run button doesn't set up the WPILib simulation environment. The [simulation guide](https://docs.wpilib.org/en/latest/docs/software/wpilib-tools/robot-simulation/introduction.html) shows the WPILib launch command.

---

[Previous Page](onboarding-b) | [Next Page](onboarding-b-2) | [Home Page](Home)
