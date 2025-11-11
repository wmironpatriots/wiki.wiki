In this guide we will go over the basics of Git and GitHub

# What is Git?
* Git is what we call a version control system
    * It allows us to keep track of different versions of our code over time.
    * We can see when files were created, how and when they've changed, and we can go back to previous versions.
* You can kindof thing about Git as a complete history of a project
* Git runs locally on your machine

# What is GitHub?
* A website for hosting Git repositories online
* Since the repository is online: 
    * Our code is backed up
    * We can easily collaborate with eachother using comments, code reviews, issues, PRs, etc.

# Why is Git important?'
* Git records everything, meaning if you accidently delete or loose something it's recoverable
* We can easily collaborate without overwriting each other's code
* We can easily track how things in the repository have changed
* We can safely create expiremental code while keeping a safe version

# Core definitions
* **Repository (aka repo)**: A project folder tracked by Git
    * Example: this very repository, `wmironpatriots/wiki`

* **Commit**:
    * *As a noun* means a single-point or snapshot in the Git history; The entire Git history is represented as a set of interrelated commits. We often use commit as a way of saying "version" or "revision"
    * *As a verb* means the action of taking or storing a snapshot of your changes. Saying "I'll commit my LED code" means that you'll take a snapshot of your code. This is usually followed by pushing your code to GitHub

* **Branch**: A parallel version of the repository that allows you to make changes without affecting the actual code. The "main" or "default" version of your code is called the "main" branch. ***You should never commit to the main branch directly.*** 

* **Merge**: To bring changes from one branch to another

* **Push**: To upload your local commits from your local repository to the global GitHub repository

* **Pull**: To download new changes from the GitHub repo to your local repo

# How Git Branching works
```mermaid
---
config:
  gitGraph:
    parallelCommits: true
---
gitGraph
    commit
    commit
    branch my-work
    commit
    commit
    commit
    checkout main
    commit
    branch your-work
    commit
    commit
    commit
    checkout my-work
    commit
    checkout main
    merge my-work
    merge your-work
```
In this example we can see that I create a branch called `my-work` where I start to work on a new cool feature. A commit later, you create a branch called `your-work` so you can work on another new cool feature. Since we both work on two different branches, we ensure that our work doesn't conflict and we don't overwrite eachother, making this very efficient. 

After we're both done with our features, we can **merge** our branches into main. This brings all of our cool changes into the main branch where we can then manage any conflicts with our code easily.

# Our general repository workflow
Here is an example git-graph of a 6423 robot codebase

```mermaid
---
config:
  gitGraph:
    parallelCommits: true
---
gitGraph
    branch development
    commit id: "setup template"
    branch feat/drive-code
    branch feat/intake-code
    branch feat/elevator-code
    branch feat/shooter-code
    checkout feat/intake-code
    commit
    commit
    commit
    commit
    checkout feat/elevator-code
    commit
    commit
    commit
    commit type: REVERSE
    commit
    checkout feat/shooter-code
    commit
    commit
    commit type: REVERSE
    commit
    commit
    checkout feat/drive-code
    commit
    commit
    commit
    commit type: REVERSE
    commit
    commit
    commit
    checkout development
    merge feat/drive-code
    merge feat/intake-code
    merge feat/elevator-code
    merge feat/shooter-code
    checkout main
    commit
    merge development tag: "a.0.0"
```

# General workflow for writing features
Lets quickly go over how you would create a theoretical feature to be merged into development.

## 1. Create an Issue
The first thing you should do when you've been told to write a new feature is **create a new GitHub issue** under the same name. To do this, open the repository you'll be working and go to the issues tab.
![img-info](./issue.png)
From here you can press the colored "New Issue" Button to start creating your issue.
![img-info](./yap.png)
The title of your issue should be the name of your feature. For example, if you've been told to write code for the intake subsystem, you should name it "Create Intake subsystem classes." Your titles should be in the present tense and imperative mood.

# 2. Clone Repo and Create Branch
Next we need to clone or download the repository from GitHub to our computer, so we can work on code locally. If I wanted to clone our wiki repository, I would go to the repository's page on github and press the colored button that says "Code."
![img-info](./clone.png)
I would then copy the url under HTTPS.

Next, I would open a 