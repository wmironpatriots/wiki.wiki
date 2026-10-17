# A.2: Assignment — Fibonacci

Write a Java program that calculates the first **64 Fibonacci numbers in under one second**.

Each number is the sum of the previous two. Start with 0 and 1:

```text
0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, ...
```

## Requirements

* Print all 64 numbers in order, starting at F0 = 0.
* Calculate the numbers in code. Don't store a list of answers.
* Use a numeric type that can hold the results. An `int` will overflow before you're done.
* Keep the calculation under one second. Measure the calculation itself, not the time it takes Java to start.

Put your code in `onboarding-A/fibonacci/` in the training repository. Keep this separate from the elevator program so their classes don't conflict.

## Expected folder structure

```text
wiki/
  onboarding-A/
    fibonacci/
      Fibonacci.java
      README.md
```

`Fibonacci.java` is an example filename. The README's commands need to match your class name. Compiled `.class` files stay out of the submission.

## Submit your work

Commit and push to **your username branch**. Use the same branch for the rest of onboarding.

Add the compile/run commands, program output, and calculation time to `onboarding-A/fibonacci/README.md`. Mark A.2 ready for review in your onboarding PR.

I'll check that all 64 numbers are correct, the program calculates them, and it runs using your instructions.

## Reading

* [FRCSoftware: Operators](https://frcsoftware.org/learning-course/stage0/operators/)
* [Fibonacci numbers](https://en.wikipedia.org/wiki/Fibonacci_sequence)

---

[Previous Page: A.1](onboarding-a-1) | [Next Page: A.3](onboarding-a-3) | [Home Page](Home)
