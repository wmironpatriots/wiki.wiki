# Our Style Guide
Our team follows our style guidelines in an extremely strict manor. Code must be clean and understandable for it to be good.

* <a href="#java-style-guide"> 1. Java Style Guide **(REQUIRED FOR ALL MEMBERS)** </a>
* <a href="#git-style-guide"> 2. Git Style Guide **(REQUIRED FOR ALL MEMBERS)** </a>

## Java Style Guide
All Java code written must follow [**The Google Java Style Guide**](https://google.github.io/styleguide/javaguide.html). It is required that you read through the entire styleguide to ensure your development code will fullfill requirements during season.

## Git Style Guide
### Branches

Use one branch named after your GitHub username. Keep all your assignments on that branch; don't add `feat/`, assignment numbers, or other prefixes.

The `main` and `development` branches are managed by the software lead. Don't commit to them directly. See the [GitHub workflow](git-and-github-workflow) for branch setup and reviews.

### Commits
* Every commit is a single atomical change. Do not make several logical changes in a single commit.
* Do not split a logical change in to multiple commits
* Commit early and often 
* Commits should be ordered logically. If commit X depends on the changes in commit Y, commit Y comes beofre commit X

Messages be descriptive yet succient. Ideally, commits are no longer than ***50 characters***. Commits must also be written in the imperative present tense

If needed, you can include a longer description of a ***72 character*** limit.

Here are some examples of good commits:
```Bash
# git commit -m "message goes here" -m "description goes here" -s

git commit -m "Increase velocity cap for intake pivot subsystem" -m "To decrease intake pivot's positioning time, velocity cap was increased from 0.5 rads/sec to 1 rads/sec" -s

git commit -m "Increase deadband for intake pivot to prevent ocilation" -m "Intake was constantly ocilating due to the narrow deadband; increased deadband from 0.01 radians to 0.1" -s

git commit -m "Remove unused command for centering game piece in intake" -s
```

Here are some examples of bad commits:
```Bash
# Nondescriptive, wrong tense. Doesn't provide full context
git commit -m "Deleted that one command for centering note" -s

# You should know why this is bad
git commit -m "I did something haha ha" -s
```

***In accordance with the code of conduct, you must always sign off your commits with `-s`***

### Pull Requests

Keep one onboarding PR open from your username branch to the base branch specified by the software lead. Title it `YOUR_USERNAME: onboarding`.

Push to that same branch for each assignment. When something is ready, leave a comment naming the assignment and explaining how to run it. Keep fixes in the same PR.

--- 

[Home Page](Home)
