# A.3: Assignment — Elevator Controller

Adapted from FRC 971’s Java training exercise.

## Goal

Create a Java program that simulates a five-floor elevator. Split it into the three classes below.

This program runs in the terminal. You can use a loop to move through floors here. On a robot, we'll need to let other code keep running while a mechanism moves.

You’ll simulate a 5-floor elevator system (floors 1-5). The elevator can:

- Move up or down between floors
- Be "called" to a specific floor by reading from user input
- Print messages as it moves

## What Your Program Should Do

- Start with the elevator at floor 1
- Calling the elevator to a new floor (from 1-5)
- Step-by-step print each floor it passes
- Reject invalid floor numbers (outside 1-5)

## How to Structure Your Code

Break your code into three classes:

### `Elevator`

- Only tracks current floor
- Can only move one floor at a time (no skipping floors)
- Recommended Methods: `moveUp()`, `moveDown()`, `getCurrentFloor()`.
- Constructor must take only one parameter: the initial floor, and print the initialization message shown below.
  ```java
  Elevator elevator = new Elevator(1);
  ```

### `ElevatorController`

- Given a target floor, tells the elevator how to move
- Provides `goToFloor(int targetFloor)` for moving to a requested floor.
- Handles printing elevator status to terminal; **the output format shown below is required**
- Prevents elevator from going to an invalid floor
- Constructor must take three parameters: the Elevator instance, the minimum floor, and the maximum floor (in that order!).
  ```java
  ElevatorController controller = new ElevatorController(elevator, 1, 5);
  ```

### `Main`

- The entry point
- Sets up and runs the program loop

## Required Output

```
Elevator instantiated at floor 1

Request floor: 3
Moving up... now at floor 2
Moving up... now at floor 3
Arrived at floor 3

Request floor: 8
Floor 8 is not a valid floor

Request floor: 1
Moving down... now at floor 2
Moving down... now at floor 1
Arrived at floor 1

Request floor: quit
```

## Testing Instructions

**Before submitting** your solution, you should test your code. 

The test is included at `onboarding-A/elevator/EvaluationTest.java` in the training repository. From that folder, compile and run it:

```sh
javac *.java
java EvaluationTest
```

**Important:** You are not allowed to modify the `EvaluationTest.java` file. All tests must pass with the provided test file.

## Expected folder structure

```text
wiki/
  onboarding-A/
    elevator/
      Elevator.java
      ElevatorController.java
      Main.java
      EvaluationTest.java
      README.md
```

Run the compile and test commands from `onboarding-A/elevator/`. Keep the provided test file unchanged. Compiled `.class` files stay out of the submission.

## Submit your work

Put your code in `onboarding-A/elevator/`. Commit and push to **your username branch**, then mark A.3 ready for review in the same onboarding PR.

Include a `README.md` in that folder with:

* The commands to compile and run the program.
* A sample session showing a valid move, an invalid floor, and quitting.
* The output from running the unmodified evaluation test.

I'll run the program and the test, then check that the three classes do the jobs described above.

---

[Previous Page: A.2](onboarding-a-2) | [Next Page: Onboarding B](onboarding-b) | [Home Page](Home)
