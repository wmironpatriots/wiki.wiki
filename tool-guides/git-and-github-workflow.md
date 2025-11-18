In this guide, we will go over our basic repository workflow and guidelines. 

## Prerequisites
**We highly recommend reading these pages before this one:**
* [Install Tooling](install-tooling)
* [Filesystems and common CLI tools](filesystems-and-cli)
* [Basic Git/GitHub](basic-git-github)

---

## Commits
We use the [Udacity Git Commit Message Style Guide](https://udacity.github.io/git-styleguide/index.html)

Commits are a group of related changes. A Git history is a list of commits ordered by when they were created. There are a few things we must remember when writing commits:
* Commits should be atomic; they should be of the smallest change possible 
* Commits should have short but descriptive messages; if you need to write more, write a description: `git commit -m "msg" -m "description" -s`
* Commits should be written in the **present tense, imperative mood**
    * Ex: Create new file
    * Ex: Delete this thing
    * Ex: Destruct robot
* Always sign-off your commits

Commit messages should be structured as follows:
```
type: message

Ex.
    add: create IntakeState.java class
    chore: update build.yml GitHub workflow
    test: create superstructure collision avoidance test
```

Pick from one of these types:
* add: A new addition
* del: A new deletion
* mod: A modification
* fix: A bug fix
* docs: Changes to documentation
* style: Formatting, missing semicolons, etc; no code change
* refactor: Refactoring production code
* test: Adding tests, refactoring test; no production code change
* chore: Updating build tasks, package manager configs, etc; no production code change

## Branches
Branches are independent Git histories split off from the main branch.

The main branch of a repository should always be clean. It should be easy to derive major changes such as full features and hotfixes, because of this we never work on or push commits to the main branch, instead we make many commits on separate branches and then squash them all into a single commit in the development branch, which will later be rebased into main.

```mermaid
---
title: Example Git diagram
---
gitGraph TB:
    branch development
    commit id: "a.0.0"
    branch feat/cool-feature
    commit
    commit
    commit
    commit
    checkout development
    merge feat/cool-feature id: "a.1.0 ~ add new feature"
```

Branches also have types. Here are the three common ones:
* feat: A new feature
* tweak: A change to an existing feature
* fix: A new fix
* hotfix: A crucial fix; Will be merged into development and main

If you are working on a major feature with many people, it may be a good idea to try using a fork workflow instead (where each assigned member works on their own fork and then merges into feature branches). Ask an experienced member for more information

## Pull Request
Pull requests are how you can get your features merged. A PR is essentially a merge request. It's a thread for discussion and review, and once your code is approved it can be merged. 

You can create pull requests on the GitHub website by going to the `Pull Requests` tab and then pressing `New Pull Request`.

When a PR is ready for review, make sure you ping another team member to check your code! You need at least 3 reviews to get merged into development (one of which can be you). Once you have your reviews, your software lead can merge!

* [About GitHub PRs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests?platform=windows)
* [Creating PRs on GitHub](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)

## Issue
These come before any work gets done on a feature, fix, etc. Issues are tasks that need to be done. We keep track of them in the repository's GitHub project. You can create new ones by going to the `Issues` tab on GitHub.

* [About Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/about-issues)
* [Creating Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-an-issue)

---
# Evaluation
Test your skills by doing the following:
* Clone this repository [wmironpatriots/wiki](https://github.com/wmironpatriots/wiki)
* Create a new branch under your username: `samIsCool123`
* ***ADD*** your name and your username to the `MEMBERS.md` file
* Push your new branch and the commits to GitHub
* Create a Pull Request to merge your branch into main
* Get one other member to review your code
* Ping software lead to finalize merge (do not DM, send a message in server)

---

[Home Page](Home)