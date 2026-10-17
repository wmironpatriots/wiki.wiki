# A.1: Java Reading

Most of our robot code is written in Java, so you'll need to get comfortable with it. This page lists what to read before starting the assignments.

## What you need to know

| Concept | How it appears in robot code |
|---|---|
| Variables and types | Store a sensor reading, target, or selected action |
| Arithmetic and units | Convert rotations into mechanism position |
| Conditions | Permit feeding only when the shooter is ready |
| Loops | Process collections; distinguish a console loop from robot updates |
| Methods | Give one action a clear name and inputs |
| Classes and constructors | Group related state and establish initial values |
| Enums | Represent a defined set of mechanism modes |
| Interfaces | Let real and simulated hardware share a contract |
| Arrays and lists | Store related objects or readings |
| Lambdas and suppliers | Pass behavior or a value that should be read later |

A class groups related state and methods. For example, an elevator stores its current floor and has methods that change it. Its controller decides which floor to move to.

A supplier lets us ask for a value later. This matters with sensors: storing a reading once is different from reading the sensor each time the robot updates.

## Reading

Pick the resource that works best for you. If you get stuck on a topic, try another explanation.

* [FRCSoftware: Java Foundations](https://frcsoftware.org/learning-course/stage0/stage-overview/) — topic-by-topic reading and exercises.
* [FRCSoftware: Debugging](https://frcsoftware.org/learning-course/stage0/debugging/) — diagnosing errors and inspecting program state.

* [Head First Java](https://www.rcsdk12.org/cms/lib/NY01001156/Centricity/Domain/4951/Head_First_Java_Second_Edition.pdf)
    * If you pick this, you should only read:
        * Chapters 1-4
        * Chapters 5-6 (you don't need to actually make the game, just understand how it works)
        * Chapters 7-8
        * Chapter 10 (ignore the date/calendar stuff at the end)
        * Chapter 11 (Just read the sections about handling exceptions)
* [Code Academy Course](https://www.codecademy.com/learn/learn-java)

Don't spend weeks trying to learn all of Java before writing anything. Get familiar with the basics, then use the assignments to practice.

If something doesn't make sense, ask another member or the software lead.


---

[Onboarding A](onboarding-a) | [Next Page: A.2](onboarding-a-2) | [Home Page](Home)
