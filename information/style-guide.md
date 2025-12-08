# Our Style Guide
Our team follows our style guidelines in an extremely strict manor. Code must be clean and understandable for it to be good.

* <a href="#java-style-guide"> 1. Java Style Guide **(REQUIRED FOR ALL MEMBERS)** </a>
* <a href="#git-style-guide"> 2. Git Style Guide **(REQUIRED FOR ALL MEMBERS)** </a>

## Java Style Guide
All Java code written must follow [**The Google Java Style Guide**](https://google.github.io/styleguide/javaguide.html). It is required that you read through the entire styleguide to ensure your development code will fullfill requirements during season.

## Git Style Guide
### Branches
Branch names have two parts: the branch's folder & the branch's actual name ~ `<folder>/<name>`

Folders exists to sort branches into catagories. This allows users to easily tell what a branch is for at a quick glance. The folders you can use are as follows:
* `feat`: stands for feature. Features branches introduce novel capabilities
* `refact`: stands for refactor. Refactorization is the process of restructoring/reformating code
* `chore`: Chores are modifications to build and codebase management files
* `fix`: A noncritical fix
* `hotfix`: A critical fix that must be merged urgently 
* `junk`: A branch for individual testing. Junk branches cannot be merged into the dev branch

Names are all lowercase and words are seperated by hyphens. Names should be short and descriptive

Here are some examples of good branches
```Bash
# Creates a branch for a new foc toggle feature for driver
git checkout -b feat/driver-foc-toggle

# Creates a branch for a new soup reset feature for driver
git checkout -b feat/bind-soup-reset

# Creates a branch for fixing intake jittering
git checkout -b fix/intake-jittering

# Junk branch for dabeycorn's random testing stuff
git checkout -b junk/dabeycorn-testing
```

Here are some examples of bad branches
```Bash
# No folder, Bad syntax, terrible description, non atomic
git checkout -b Redo_all_driver_controller_stuff

# this should be a junk branch bruh
git checkout -b just-testing
```

There are two branches that aren't in any catagory:
* The `main` branch
* The `development` branch

These branches are for managing releases and contain code suitable for running on the robot by drive team.

Branches should never be merged on your local, always use Pull Requests.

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
Pull requests are always only merged into development. When creating a PR, the title should be the branch name followed by a short but descriptive summary of your feature. Use the imperative present tense.

```
Format:
    folder/branch-name: description
```

If you need to provide more context about your PR, do that in the description. Remember to write concisely.

--- 

[Home Page](Home)